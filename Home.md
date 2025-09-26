# Welcome to the Son of Anton Wiki

## Whats With the Name

Why 'Son of Anton'? This open source project was developed out of a NAS I built for my employer which was named 'Anton' after Anton in the TV Show Silicon Valley.

## What is this Project

The aim of this project is to allow people to automate the creation of a NAS using [SaltStack](https://saltproject.io/) states. I use this project to build virtual NAS machines that I can play with and test new scripts and salt states. 

## What is Salt

Salt is an open source Infrastructure as Code (IaC), configuration management, and automation tool. It allows you to control and manage multiple servers (called minions) from a single central server (the master). Cool, right?

With Salt, you define declarative state files that describe exactly how a system should be configured. When these states are applied, Salt automatically brings the target system into that desired state by installing packages, managing files, starting services, and more.

This is perfect for Son of Anton, since we can use Salt states to codify the system’s configuration. Whenever we deploy or rebuild, Salt ensures the machine is always set up exactly as defined making it consistent, repeatable, and version controlled. 

Use the pages in this wiki to see how the various parts of Son of Anton work.

This project is supplied as is and has been tested several times on Debian 13 VM running in Parallels.

