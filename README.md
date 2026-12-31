# Automated EV Charging Device

A small vehicle that drives to a wall, holds contact with a simulated charging port and returns to where it started, with no programmable parts. Built by a team of 5, which I co-led, for the IMechE Design Challenge.

![CAD model of the device](Car%20New%20v44.png)

**[Project page](https://rishitm05.github.io/projects/imeche-ev.html)** | **[Design portfolio (PDF)](IMechE%20Design%20Portfolio.pdf)** | **[Poster (PDF)](Poster.pdf)**

## Main results

- Minimum FEA safety factor above 6
- 12 seconds of timed wall contact, using only a motor and limit switches
- 1.12 kg total weight

## How it works

As the wheels turn, they move a nut along a lead screw, which measures how far the device has travelled. At the wall, a slow motor turns for 12 seconds and presses a limit switch, which reverses the drive. When the nut gets back to its starting position, it presses another switch and the device stops.

## What I did

- Co-led the team through design, build, testing and a design review
- Modelled the chassis and powertrain in Fusion 360 and produced the engineering drawings
- Checked the chassis using FEA

**Tools:** Fusion 360, FEA, Python

## Videos

If the videos don't play on GitHub, they are also on [Google Drive](https://drive.google.com/drive/folders/1KBv4R8Y26odJFYfh9Q8WARehEIZfnwx5?usp=drive_link).
