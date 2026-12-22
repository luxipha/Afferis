# Hardware inventory and sourcing

Research candidate list — 22 December 2026. Not a compatibility-tested BOM, clinical device design, or purchase order. USD prices are planning references or estimates, not delivered quotes; check stock, shipping to Vietnam, taxes, connectors, model revisions and support before purchase.

**Start with the laptop and camera you already own.** No implant, physical neural stimulation equipment or drone is required for the first milestone.

## A. Desktop prototype (buy only what is missing)

| Qty | Component | Purpose / selection | Source | Indicative USD |
|---:|---|---|---|---:|
| 1 | Existing laptop or desktop | Python, OpenCV, simulation; discrete GPU optional initially | Existing equipment | 0 |
| 1 | Standard UVC USB webcam | RGB capture; 720p or 1080p is adequate initially | Local computer retailer; [Logitech cameras](https://www.logitech.com/en-us/products/webcams.html) | 0–60 |
| 1 | Tripod / webcam stand | Stable repeatable viewpoint | Local photography/electronics retailer | 10–25 |
| 1 | USB cable compatible with camera | Stable data and power; use a data-rated cable | Local retailer | 5–15 |
| 1 | Printed calibration checkerboard and ruler | Calibration and measured-distance test scenes | Print locally | 2–10 |
| 1 | Optional external SSD | Test recordings and reproducibility artifacts | Local computer retailer | 40–100 |

Minimum: approximately $0 if using existing camera/computer; incremental webcam/stand/cable/calibration allowance $17–110 if required. Optional storage excluded.

## B. Embedded vision bench (choose one processing board)

| Qty | Component | Why / compatibility | Source | Price reference / allowance |
|---:|---|---|---|---:|
| 1 | NVIDIA Jetson Orin Nano Super Developer Kit (8 GB) | Accelerated AI; 67 INT8 TOPS manufacturer specification; development bench, not a microdrone payload | [NVIDIA](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-orin/nano-super-developer-kit/), [Hshop Vietnam](https://hshop.vn/may-tinh-nhung-ai-nvidia-jetson-orin-nano-super-developer-kit), [Pi Vietnam](https://pivietnam.com.vn/ai-computer-pivietnam-com-vn/nvidia-jetson-orin-nano-pivietnam-com-vn) | $249 reference; local quote may differ |
| OR 1 | Raspberry Pi 5 (8 GB) | Lower-cost general-purpose Linux board; benchmark inference first | [Raspberry Pi](https://www.raspberrypi.com/products/raspberry-pi-5/), [Pi Vietnam](https://pivietnam.com.vn/) | $80–120 planning allowance |
| 1 | Board-specific power supply | Stable input at manufacturer's rated supply | Board vendor | $15–35 if not included |
| 1 | Board-specific cooler/enclosure | Thermal stability and protection | Board vendor | $15–40 if not included |
| 1 | Storage: microSD or compatible NVMe SSD | OS, logs and models; check board boot support | Board vendor or computer retailer | $15–80 |
| 1 | Luxonis OAK-D Lite (fixed or auto-focus) | RGB and stereo depth, onboard processing, USB connectivity; choose focus version for the experiment | [Luxonis](https://shop.luxonis.com/collections/all/products/oak-d-lite-1) | $269 listed |
| OR 1 | Raspberry Pi Camera Module 3 / Wide | Compact RGB CSI camera for Raspberry Pi; does not directly measure stereo depth | [Raspberry Pi](https://www.raspberrypi.com/products/camera-module-3/) | $25–45 allowance |
| 1 | Compatible USB 3 data cable or Pi 5 camera ribbon | Match camera interface; check OAK cable included / Pi 5 connector | Camera vendor | $5–15 |
| 1 | Powered USB hub (optional) | Useful only if peripherals exceed stable host power; check power/data compatibility | Computer retailer | $15–40 |

Illustrative planning total: Pi 5 + RGB camera and basic accessories ~$140–300; Jetson + OAK-D Lite and basic accessories ~$540–690, before shipping/tax. Do not add both computers or both cameras unless an experiment needs them. Prices for accessories are estimates. Existing laptop + OAK-D Lite is another valid interim configuration.

## C. Optional environmental sensors

These are candidates for specific later experiments, not a requirement to buy every sensor. Prefer the IMU/depth already available on the selected platform.

| Qty | Candidate | Function | Supplier / reference | Allowance |
|---:|---|---|---|---:|
| 1 | ESP32-S3-DevKitC-1 | Sensor interface/peripheral experimentation | [Espressif board documentation](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide.html), Hshop, DigiKey | $10–25 |
| 1 | VL53L1X breakout | Supplemental short-range time-of-flight measurements | [STMicroelectronics](https://www.st.com/en/imaging-and-photonics-solutions/vl53l1x.html), Adafruit, Hshop | $10–25 |
| 1 | Benewake TFmini Plus | Supplemental single-point range measurements | Benewake, DigiKey, Hshop (verify model) | $40–80 |
| 1 | BNO085 breakout | IMU orientation experiments; check axes and calibration | Adafruit or electronics distributor | $20–40 |
| 1 | u-blox M10 GNSS module | Later outdoor location experiments; not an indoor positioning solution | [u-blox](https://www.u-blox.com/), Holybro | $25–70 |
| 2+ | DWM3001C evaluation boards | Optional relative ranging/localization; anchor geometry and accuracy need testing | [Qorvo](https://www.qorvo.com/), Mouser/DigiKey | Obtain quote per board |
| 1 | Optical-flow module | Motion relative to textured ground; performance varies with lighting/surface | Bitcraze Flow deck or flight controller vendor | $30–80 |
| 1 | Barometer breakout | Supplemental altitude estimate | Hshop, DigiKey | $5–20 |

## D. Aerial research platforms (later; choose one)

### Microdrone route

- [Bitcraze Crazyflie 2.1 Brushless AI bundle](https://store.bitcraze.io/products/the-ai-bundle-crazyflie-2-1-brushless): candidate integrated miniature research platform with an AI deck and flight-positioning hardware. Check current availability, supplied radio and charger, guards and deck compatibility. Obtain an up-to-date quote; reserve roughly $800–1,100 for the bundle and essential spares as a provisional budget, not a verified delivered price.
- [AI-deck documentation](https://www.bitcraze.io/documentation/tutorials/getting-started-with-aideck/) and [datasheet](https://www.bitcraze.io/documentation/hardware/ai_deck/ai_deck-datasheet.pdf): small camera, low-power GAP8 processor and Wi-Fi; limited image resolution and processing compared with a desktop camera.
- [Flow deck v2](https://www.bitcraze.io/flow-deck-v2/): positioning aid; validate surfaces and lighting.
- Additional radio adapter, batteries, original charger, propeller spares and guards only as needed after checking kit contents.

**Do not mount a Jetson development kit or OAK-D Lite on a Crazyflie.** They are separate bench components; an aerial payload must be selected against the aircraft's verified mass, power, centre of gravity and flight-time limits.

### Larger modular bench flight route

- [Holybro PX4 Development Kit – X500 v2](https://holybro.com/products/px4-development-kit-x500-v2): larger research aircraft; manufacturer listing from $609 depending on flight controller, GPS and radio configuration. Some variants may be unavailable.
- The X500 is not a suitable first near-user prototype. It is a controlled-area robotics test platform only.
- Choose telemetry frequencies permitted in the experiment location; verify local flight authorization and operator requirements.

### Custom-development component checklist (after reviewing purchased kit)

| Qty | Item | Acceptance / sourcing |
|---:|---|---|
| 1 | Frame and mounting hardware | Aircraft manufacturer, appropriate stiffness and rated mass |
| 4 | Matched motors | Manufacturer-compatible propulsion components |
| 4 or 1 set | Matched ESCs | Compatible with propulsion and flight controller |
| 4 + spares | Approved propellers | Correct orientation, dimensions and guards |
| 1 | Flight controller | Pixhawk-family or platform-specified controller; not an AI host |
| 1 | Power distribution/regulation | Manufacturer-rated and compatible with board/payload |
| 1 | GNSS/compass (outdoor) | Controller-vendor compatible |
| 1 | Positioning/optical-flow system (indoor) | Validate in controlled flight area |
| 1 | Independent manual control and telemetry | Platform-approved radio and ground station |
| 2–3 | Manufacturer-approved flight batteries | Appropriate ratings and handling |
| 1 | Manufacturer-compatible charger | Follow battery and charger safety instructions |
| 1 set | Propeller guards and spare parts | Platform-specific; guards do not make flight near people safe |
| 1 | Lightweight camera and data link | Verified payload, power, latency and data reliability |
| 1 | Mount and cable strain relief | Verify mechanical fit and vibration effects |
| 1 | Dedicated test-area safety equipment | Risk assessment, separation barriers and qualified oversight |

This is a category inventory, not assembly instructions. Use manufacturer's validated components and operating guidance. Do not operate near bystanders or participants.

## E. Basic workshop kit

| Item | Qty | Supplier | Estimate |
|---|---:|---|---:|
| Digital multimeter | 1 | Hshop / electronics retailer | $15–60 |
| Temperature-controlled soldering station | 1 | Electronics retailer | $30–100 |
| Bench power supply (for low-voltage bench electronics) | 1 | Electronics retailer | $40–120 |
| Breadboard and jumper wires | 1 set | Hshop | $5–20 |
| ESD mat, eye protection, hand tools | 1 set | Electronics retailer | $20–60 |
| USB logic analyzer (optional) | 1 | Distributor | $10–40 |
| Oscilloscope (optional, only if needed) | 1 | Electronics test equipment supplier | Quote |
| Connectors, cable ties, heat shrink, mounting parts | set | Hshop / DigiKey | $10–35 |

## F. Supplier directory

- Vietnam: [Hshop](https://hshop.vn/), [Pi Vietnam](https://pivietnam.com.vn/) — local board and electronics sourcing.
- International: [DigiKey](https://www.digikey.com/), [Mouser](https://www.mouser.com/), [Adafruit](https://www.adafruit.com/), [SparkFun](https://www.sparkfun.com/) — datasheets and development breakouts.
- Manufacturers: NVIDIA, Raspberry Pi, Luxonis, Bitcraze and Holybro (linked above).

Supplier links are starting points; no purchase, shipping eligibility, stock reservation or guaranteed compatibility is implied.

## G. Neural hardware: research partnership only

Visual cortical prostheses and retinal prostheses are specialist medical research systems, not generic electronic peripherals. This project does not specify a purchasable implant or stimulation hardware, build an implant, or connect electronics to people. See [neural-interface research](../research/neural-interfaces.md).

## Procurement record

Before purchasing, record part number, revision, quantity, data interface, supported OS/SDK, power requirements, mechanical dimensions/weight, price in local currency, shipping, seller warranty, and reason for purchase. Review the [roadmap](../ROADMAP.md) gate first.
