# Network Segmentation and Security Project

An independent project in which I designed, built and tested a segmented network
around least privilege, with an isolated area for practicing security skills.

This write-up covers my design reasoning and what I learned. Equipment, software
products, addressing, layout, rules and current security status are left out on
purpose. Publishing them would help an attacker more than a reader.

## Goals

- Keep trusted systems, untrusted devices and security testing apart
- Limit how far a problem on one device can spread
- Practice building, testing and troubleshooting a working network

## Design principles

| Principle | How I applied it |
|---|---|
| Least privilege | Each group of devices gets only the access it needs |
| Deny by default | New segments start closed, and access is opened deliberately |
| Separate management | Administrative access is kept apart from everyday use |
| Plan for failure | I kept a way back until the replacement was tested |
| Test, don't assume | I checked each control from the device's side, not just in the settings |

## Lessons from troubleshooting

**A strict rule can block something you need.** Devices could reach the internet
but could not look up names. My first two theories fit the symptoms and were
wrong. The cause was a rule doing exactly what I had told it to do. I added a
narrow exception and kept the broader protection.

**A passing test can be misleading.** A test device had quietly joined a different
network, so its results said nothing about the one I was testing. I now confirm
which path a test is using before I trust the result.

**Order matters when changing access.** I once closed my old way in before the new
one was ready. Now I build and verify the new path first.

**Write it down as you go.** Notes on symptoms, theories and fixes saved more time
than any tool.

## Skills practiced

- Network segmentation and access control design
- Firewall policy planning and testing
- Virtualization and Linux administration
- Structured troubleshooting
- Change planning and rollback
- Technical documentation written for a public audience

## What this repository leaves out

I treat documentation as part of the attack surface. Before publishing, I check
for equipment and software names, versions, addresses, network names, diagrams,
rules, known gaps, screenshots, and personal details. I check the
commit history as well as the current files.
