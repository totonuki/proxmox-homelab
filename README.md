# Proxmox Homelab

A self-built virtualisation and infrastructure project focused on
cybersecurity, networking, Linux administration and system management.

## Project Overview

This repository documents a homelab that I designed, built and maintain myself. It's a single Proxmox VE server housed in a 10-inch mini rack, which I've been developing since summer 2026 alongside the third year of my cybersecurity degree.

The homelab serves two purposes. In practical terms, it brings the services I use day to day, including media, file storage and personal cloud services, onto one machine that I fully control. As a learning environment, it gives me somewhere to put what I study into practice: administering Linux systems, building virtual networks, controlling what can reach each service, and finding where my own configuration falls short.

Two constraints have shaped the design more than anything else. The server is built around a small-form-factor PC, chosen so that it fits neatly into a compact rack in a cupboard, which limits both expansion and memory. It also runs on my student accommodation's shared network, which I don't manage: I have no access to the router and no ability to forward ports. A large part of the project has been working within those limits, in particular keeping every service reachable for me without exposing any of them to the internet.

### Objectives

- Run a reliable, always-on virtualisation platform on compact, modest hardware.
- Keep services separated from one another, so that a problem in one is contained rather than affecting the rest.
- Provide remote access to my services without making any of them publicly accessible.
- Apply the principle of least privilege to accounts, services and access to storage.
- Document the environment accurately, including its known weaknesses and the improvements I have planned.

### About This Documentation

This README is being written section by section as the project develops. Everything it describes is based on the live configuration of the server rather than on memory or intentions. Where something is planned but not yet in place, it is labelled as such.

## Infrastructure

To be documented.

## Virtual Machines and Containers

To be documented.

## Network Architecture

To be documented.

## Security Architecture

To be documented.

## Backup and Recovery

To be documented.

## Future Improvements

To be documented.
