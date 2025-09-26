# Boot Strap

The `bootstrap.sh` script will:

### Base Tools

The first function:

```
baseSoftware() {
# Make sure some basic apps are installed. Tools for work post deployment
    apt-get install wget curl screen vim -y
}
```

These tools are installed at this stage for further work post setup.

### Salt Install

This the biggest function of the script and will setup salt:

```
saltInstall() {
# Ensure keyrings directory exists
    mkdir -p /etc/apt/keyrings

# Import Salt keys
    curl -fsSL https://packages.broadcom.com/artifactory/api/security/keypair/SaltProjectKey/public \
        | tee /etc/apt/keyrings/salt-archive-keyring.pgp >/dev/null
    curl -fsSL https://github.com/saltstack/salt-install-guide/releases/latest/download/salt.sources \
        | tee /etc/apt/sources.list.d/salt.sources >/dev/null

# Update and pin Salt version
    apt-get update
    cat >/etc/apt/preferences.d/salt-pin-1001 <<'EOF'
Package: salt-*
Pin: version 3006.*
Pin-Priority: 1001
EOF

# Install both master and minion
    apt-get install salt-master salt-minion -y

# Create /opt/son-of-anton/salt for state files
    mkdir -p /opt/son-of-anton/salt
    chmod 755 /opt/son-of-anton/salt
    
# Configure master to use /opt/son-of-anton/salt
    mkdir -p /etc/salt/master.d
    cat >/etc/salt/master.d/roots.conf <<'EOF'
file_roots:
  base:
    - /opt/son-of-anton/salt
EOF

systemctl restart salt-master


# Point minion to local master; set stable ID; prefer IPv4
    MINION_ID="$(hostname -f 2>/dev/null || hostname)"
    mkdir -p /etc/salt/minion.d
    cat >/etc/salt/minion.d/local.conf <<EOF
master: 127.0.0.1
id: ${MINION_ID}
ipv6: False
EOF
    echo "${MINION_ID}" >/etc/salt/minion_id

    H="$(hostname)"
    F="${MINION_ID}"
    grep -qE "^\s*127\.0\.1\.1\s+${F}\b.*\b${H}\b" /etc/hosts || \
        sed -i "1i127.0.1.1 ${F} ${H}" /etc/hosts
# Ensure ::1 line exists and includes our hostnames, so AAAA lookups resolve instantly
    if grep -q '^::1' /etc/hosts; then
        grep -qE "^::1 .*\\b${F}\\b" /etc/hosts || sed -i "s/^::1.*/& ${F} ${H}/" /etc/hosts
    else
        printf "::1 localhost ip6-localhost ip6-loopback %s %s\n" "$F" "$H" >>/etc/hosts
    fi
# Explicitly disable IPv6 on the master too to prevent IPv6 errors
    echo "ipv6: False" >/etc/salt/master.d/ipv6.conf
    echo "ipv6: False" >/etc/salt/minion.d/ipv6.conf


    systemctl enable salt-master && systemctl restart salt-master
    sleep 3

# Fresh minion keys on first connect
    systemctl stop salt-minion 2>/dev/null || true
    rm -rf /etc/salt/pki/minion/* 2>/dev/null || true

# Start the minion service
    systemctl enable salt-minion && systemctl start salt-minion
    sleep 3

# Cool little loop to wait for the salt minion key to talk back to the master
    WAIT_TIMEOUT=180
    waited=0
    echo "[i] waiting for '${MINION_ID}' to show under unaccepted keys (pre)…"
    while ! salt-key -l pre 2>/dev/null | awk 'NF' | grep -Fxq "${MINION_ID}"; do
        if salt-key -l acc 2>/dev/null | awk 'NF' | grep -Fxq "${MINION_ID}"; then
            echo "[i] key already accepted for ${MINION_ID}"
            break
        fi
        if [ "${waited}" -ge "${WAIT_TIMEOUT}" ]; then
            echo "[!] timed out waiting for ${MINION_ID} to appear under unaccepted keys"
            salt-key -L || true
            break
        fi
        echo "[…] still waiting (${waited}/${WAIT_TIMEOUT}s)…"
        sleep 5
        waited=$((waited+5))
    done

    if salt-key -l pre 2>/dev/null | awk 'NF' | grep -Fxq "${MINION_ID}"; then
        echo "[i] accepting key for ${MINION_ID}"
        salt-key -a "${MINION_ID}" -y
    fi
    echo "Pausing for 30 seconds for minion to be fully added. Test ping to follow..."
    sleep 30
    salt '*' test.ping
}

```

We first start off by downloading the salt repo keys and then `curl` the repos into `salt.sources` files. The script will then run an update, pin he version of salt so we have a stable release and then install salt.

We aren't using salt's default base roots (`/srv`) for our salt states but instead we want to use `/opt/son-of-anton/salt`. So the script will create that directory and then will create a dropper file for salt to point the salt master to `/opt/son-of-anton/salt` for states. We then restart the salt master so that salt can use the new base roots.

For our NAS we re running the salt master and salt minion on the same machine so the script will then create a file dropper file and sets `127.0.0.1` as the master IP. The script will also disable IPv6 since we aren't using it. Salt will then be restarted to pick up these new settings.

Now we want to get the minion key accepted by our master. The script will delete any keys ready for a fresh start followed by a command to start the salt minion service. Starting the service will cause the salt minion service to send its key back to the salt master. But this can take a few seconds or a few minutes so the script will run a loop to wait for the key to appear in the out put of `salt-key -L`. Once the key pops up, the master will accept it.

### Disk Mappings

In the quick start guide, its detailed to use 2 x 5GB disks and 2 x 10GB disks. That is our disk mapping function:

```
diskMappings() {
    META_FILE="/opt/son-of-anton/salt/zfs/metaDisks.txt"
    DATA_FILE="/opt/son-of-anton/salt/zfs/disks.txt"

# if statement to find the disk mappings and put them into two text files ready for ZFS
    lsblk -dn -o NAME,TYPE,SIZE | awk '$2=="disk"{print $1,$3}' | tail -n +2 | while read -r name size; do
    if [[ "$size" == "5G" ]]; then
        echo "/dev/$name" >> "$META_FILE"
    elif [[ "$size" == "10G" ]]; then
        echo "/dev/$name" >> "$DATA_FILE"
    fi
    done

# Spit the files out to terminal for feedback
    echo "Meta (5G) disks:"
    cat "$META_FILE"
    echo
    echo "Data (10G) disks:"
    cat "$DATA_FILE"
}
```

can look for those disks sizes and populate two text files with the Linux mappings. That way when we run our ZFS state, the state will look at those text files to see what disks need to be used to create the pool.

### Main

Finally we have our main function:

```
main() {
    baseSoftware
    saltInstall
    diskMappings
    
# Now runs a few one shot salt states
    echo "Installing ZFS"
    salt '*' state.apply zfs.zfs
    echo "Building ZFS Pool"
    salt '*' state.apply zfs.pool
    
# Show pool information for feedback/comfort! 
    echo "Pool Information"
    zpool list
    
# Now runs the top.sls file
    echo "Running full salt build"
    salt '*' state.apply test=false
}
```

This function pulls together the other functions followed by running a few salt commands:

`salt '*' state.apply zfs.zfs` - runs the ZFS state to install ZFS.
`salt '*' state.apply zfs.pool` - run the pool state to build our ZFS disks and create a filesystem on them.

We then `zpool list` which will show us our ZFS pool. It's nice to see a created pool at this stage!

Finally we run `salt '*' state.apply test=false` which will run the `top.sls` meta state file which in turn calls the other salt states to complete the build.





