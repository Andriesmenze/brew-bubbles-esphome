![Brew Bubbles logo](graphics/BB%20full%20logo.png "Brew Bubbles")
---
*It beats watching the grass grow!*

> **Moved:** the ESPHome configuration now lives in the standalone [vanderMerkProjects/brew-bubbles-esphome](https://github.com/vanderMerkProjects/brew-bubbles-esphome) repository. This fork is archived and no longer updated.

> **About this fork:** this is a fork of [lbussy/brew-bubbles](https://github.com/lbussy/brew-bubbles) by Lee C. Bussy. It replaces the 2.2.3 Arduino firmware with an [ESPHome](https://esphome.io) configuration for the same Brew Bubbles shield, so the counter reports straight to Home Assistant. The hardware, bracket and assembly documentation are unchanged from the original project. The introduction below is the original project's and describes the 2.2.3 firmware; see [ESPHome firmware](#esphome-firmware) for what this fork does differently.

I just did a Google search:

![alt text](https://raw.githubusercontent.com/lbussy/brew-bubbles/master/graphics/Google.png "Brew Bubbles")

That seems to be pretty important to many homebrewers. Nobody agrees what's "right," and about all the Internet can do is help you pass the time in between trips to stare at the airlock.

Wouldn't it be great if someone made something to tell you when your airlock is bubbling? At the very least, it would cut down on your significant other asking you where you are going at 2:00 AM as you tiptoe out of the bedroom by the light of your cellphone. I mean, we're in a day and age where you can ask your television questions. You'd think someone would make something that could help. What if you don't have computers connected to your grain bin and antennas on your growlers?

Enter Brew Bubbles.

![alt text](https://raw.githubusercontent.com/lbussy/brew-bubbles/master/bracket/12.jpg "Brew Bubbles")

Brew Bubbles will happily count every bubble and report it to you on a web page served by its own web server. Not enough? Brew Bubbles optionally allows you to hook in a couple of very inexpensive and standard temperature probes to display the fermenter and room temperature.

![alt text](https://raw.githubusercontent.com/lbussy/brew-bubbles/master/graphics/webpage.jpg "Brew Bubbles")

Still not enough, you say?

Well, if you want to go crazy, you can connect Brew Bubbles to [Brewer's Friend](https://www.brewersfriend.com/) and integrate the readings with your recipe journal and see how it all graphs out. Already wired at home? Connect Brew Bubbles into [BrewPi Remix](https://www.brewpiremix.com) or [Fermentrack](https://www.fermentrack.com) and amaze your friends!

Have I piqued your interest? Want to know how to get started? I'm glad you asked. The average garage handyman can build brew Bubbles for around $10, and it takes all of an hour before you are up and running.

## ESPHome firmware

The 2.2.3 web page and the Brewer's Friend, BrewPi Remix and Fermentrack integrations described above belong to the original firmware. The ESPHome firmware has its own status page and sends its readings to Home Assistant, which can forward them to other services.

This fork adds an [ESPHome](https://esphome.io) configuration for the Brew Bubbles shield in [`esphome/`](esphome/). It counts bubbles the same way as the original firmware (rising edges over a 60 s loop, reported as the average of the last 15 readings), reads the optional room and vessel DS18B20 probes, and reports to Home Assistant through the built-in ESPHome integration. See [docs/esphome/index.md](docs/esphome/index.md) for setup, the entity list, and how it compares with the 2.2.3 firmware.

The 2.2.3 PlatformIO source is no longer part of this fork's working tree. The released binaries and a source archive are kept in [`preserved/2.2.3/`](preserved/2.2.3/), and the full source remains in the git history and the [upstream repository](https://github.com/lbussy/brew-bubbles).

Report problems with the ESPHome configuration in the [brew-bubbles-esphome issues](https://github.com/vanderMerkProjects/brew-bubbles-esphome/issues), not upstream.

## Original project

The [full documentation](https://brew-bubbles.readthedocs.io/en/latest/) covers the hardware, assembly and the 2.2.3 firmware.

The original Brew Bubbles is a mature, stable product with no intended roadmap changes. It is maintained for historical reference only. No new releases, upgrades, or individual support are promised. For the original hardware and firmware, ask questions in the upstream [GitHub Discussions](https://github.com/lbussy/brew-bubbles/discussions) and report reproducible defects in its [GitHub Issues](https://github.com/lbussy/brew-bubbles/issues). The original [HomeBrewTalk thread](https://homebrewtalk.com/threads/brew-bubbles-web-enabled-airlock.673559/) remains available as a historical community resource.

I really hope some of you will get some use out of this.
