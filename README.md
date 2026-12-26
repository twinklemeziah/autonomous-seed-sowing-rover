# Autonomous Seed-Sowing Rover

![Domain](https://img.shields.io/badge/domain-Agricultural%20Robotics-green)
![Status](https://img.shields.io/badge/status-documentation%20%2F%20starter-blue)

An agricultural robotics project designed to automate seed placement across farmland, improving planting consistency while reducing repetitive manual effort.

---

## Functional Architecture

```mermaid
flowchart LR
    PWR["Power System"] --> CTRL["Embedded Controller"]
    SNS["Sensors (Position / Obstacles)"] --> CTRL
    CTRL --> DRV["Motor Drivers & Drive Motors"]
    CTRL --> DISP["Seed-Dispensing Mechanism"]
```

## Seed-Spacing Relation *(Reference)*

For target seed spacing `s` and constant rover speed `v` (neglecting wheel slip):

```text
t = s / v
```

Example: for `s = 0.3 m` and `v = 0.2 m/s`, the ideal drop interval is `t = 1.5 s`.

## Key Engineering Considerations

- Wheel slip and uneven soil conditions
- Seed-size variation and dispensing repeatability
- Motor torque vs. chassis weight and terrain slope
- Battery runtime and field serviceability
- Straight-line tracking and obstacle detection

## Repository Structure

```text
autonomous-seed-sowing-rover/
├── firmware/       # Drive control, dispensing timing, sensor logic
├── hardware/       # Wiring, motor driver specs, power budget
├── mechanical/     # Chassis CAD & seed-dispenser mechanism
├── docs/           # Interview prep & field-test notes
├── LICENSE
└── README.md
```

## Pending Details to Add

- [ ] Chassis dimensions and drivetrain configuration
- [ ] Seed-dispensing mechanism details (auger / disc / servo / solenoid)
- [ ] Selected controller, motor drivers, motors, and battery specs
- [ ] Sensors and navigation approach (encoder / IMU / ultrasonic / GPS)
- [ ] Field-test spacing accuracy measurements

## License

Released under the [MIT License](LICENSE).
