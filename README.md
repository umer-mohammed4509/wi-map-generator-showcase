# Wi-Map generator

**A predictive Wi-Fi and Bluetooth heatmap planner that runs in the browser**, built by [Umer Mohammed](https://github.com/umer-mohammed4509).

Wi-Map generator takes a floor plan or DXF drawing and turns it into a wireless design. You draw the walls, place access points by hand or automatically, and watch coverage, capacity and channel maps update as you work. Every radio stays within the chosen country's rules. When the design is done, it produces a design report, an AP list and a priced parts list.

**The planner is private.** [Request access](https://github.com/umer-mohammed4509/wi-map-generator-showcase/issues/new?template=request-access.yml) and I'll send you an invitation.

![Signal heatmap](docs/screenshots/heatmap.png)

## What it does

### Plan coverage
Upload a PNG, JPEG, SVG or PDF floor plan, or a DXF drawing with its layers, walls and room names. Then crop it and set the scale. Walls come in six materials and can be found automatically on plan images. Place APs by hand, or let auto-place cover the area to your targets. Maps show signal, second-strongest AP, SNR, uplink, data rate, co-channel overlap and target checks on 2.4, 5 and 6 GHz. Several floors in one project pass signal through the slabs between them.

### Size for capacity
Set the number of clients, what they do and the band split, or draw client groups where people gather. The capacity map shows each AP's airtime and flags radios over the limit. "Add APs for capacity" adds access points until the load fits.

![Capacity map](docs/screenshots/capacity.png)

### Design within the rules
Pick the country first, and the planner offers only what that country allows: bands, channel widths, DFS channels and power. It covers 181 countries from the Linux wireless regulatory database, plus FCC and ISED limits for the US and Canada and 6 GHz standard power. A rules check lists anything that would break the rules and fixes it in one click.

![Country rules and co-channel map](docs/screenshots/country-rules.png)

### Choose the hardware
A catalog of 452 access points from 28 brands, back to 802.11b, with antenna gain, power and streams, plus custom models. Each value is marked Sourced, Part sourced or Typical. Directional antennas have a pattern, facing and tilt, and vendor Planet (MSI) pattern files load directly.

![AP catalog](docs/screenshots/ap-catalog.png)

### Cable it and price it
Place network closets and the planner works out every cable run, flags runs past 90 m, and counts switch ports and the PoE budget. It builds a parts list with APs, switches, patch panels, cable, jacks and transceivers, priced in your currency and exported as CSV.

![Cabling and parts list](docs/screenshots/cabling.png)

### Plan BLE on the same floor
Switch to BLE to place beacons, gateways or AP BLE radios for proximity, wayfinding or asset tracking. Maps show BLE signal, devices heard and estimated location accuracy. Battery life and gateway load come with the design.

![BLE location accuracy](docs/screenshots/ble.png)

### Model the real building
Add racks, metal cabinets and other objects that block signal, and microwave ovens, Bluetooth and other devices that add interference. Typed signal readings from site calibrate the model to the building.

### Hand it over
Export the design report as one HTML file with every map, target result, the AP list, the parts list and the assumptions. Heatmap images, AP and BLE lists, and project files export too.

![Design report](docs/screenshots/report.png)

## How it's built

- **One HTML file:** plain JavaScript with no frameworks or build step. The radio engine runs in a Web Worker, with walls, slabs and objects traced in 3D, the 3GPP TR 38.901 antenna model, and least-squares calibration.
- **Runs anywhere:** open it in Chrome or Edge with nothing to install. Projects save in the browser and as project files.
- **Data with sources:** AP figures from vendor data sheets, country rules from wireless-regdb, and slab and material losses from ITU-R P.1238 and published measurements.

## Contributors

- **[Umer Mohammed](https://github.com/umer-mohammed4509)**: owner. Idea, product direction, features and testing.
- **[Claude](https://claude.ai)** (Anthropic): code, research and documentation, working with Umer.

## Get access

The planner is shared by invitation. [Open an access request](https://github.com/umer-mohammed4509/wi-map-generator-showcase/issues/new?template=request-access.yml) with your GitHub username and what you'd like to do with it.

---

© 2026 Umer Mohammed. Screenshots show sample data.
