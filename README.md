# spec2driver-hdc1080

`#![no_std]` `I2C` Rust driver for **HDC1080** (Texas Instruments), compiled from its PDF datasheet by `spec2driver`.

## Quickstart

Add the crate to your firmware `Cargo.toml`:

```toml
[dependencies]
spec2driver-hdc1080 = { path = "./spec2driver-hdc1080" }
embedded-hal = "1.0"
```

Bring up the device in `#![no_std]` Rust:

```rust
use spec2driver_hdc1080::{Driver, DriverError, regs};

use embedded_hal::i2c::I2c;

pub fn bring_up_hdc1080<I2C, E>(i2c: I2C) -> Result<Driver<I2C>, DriverError<E>>
where
    I2C: I2c<Error = E>,
{
    let mut driver = Driver::new(i2c);
    driver.verify_chip_id()?;
    driver.init()?;
    let _raw = driver.read_temperature()?;
    let cfg = regs::ConfigurationBits::from_raw(0x1000).with_rst(1);
    driver.write_configuration(cfg.raw())?;
    Ok(driver)
}
```

## Verify locally

Run the generated unit tests and `embedded-hal-mock` bus-simulation suite:

```bash
cargo test
```

## Register map (8 registers)

| Register | Address | Width | Access | Reset | Datasheet page |
| :--- | :--- | ---: | :---: | :--- | ---: |
| `TEMPERATURE` | `0x00` | 16 | `RO` | `0x0000` | p.14 |
| `HUMIDITY` | `0x01` | 16 | `RO` | `0x0000` | p.14 |
| `CONFIGURATION` | `0x02` | 16 | `RW` | `0x1000` | p.15 |
| `SERIAL_ID_0` | `0xFB` | 16 | `RO` | `-` | p.15 |
| `SERIAL_ID_1` | `0xFC` | 16 | `RO` | `-` | p.15 |
| `SERIAL_ID_2` | `0xFD` | 16 | `RO` | `-` | p.15 |
| `MANUFACTURER_ID` | `0xFE` | 16 | `RO` | `0x5449` | p.15 |
| `DEVICE_ID` | `0xFF` | 16 | `RO` | `0x1050` | p.16 |

## Head-to-Head Comparison Repositories
- **Spec2Driver Compiler & 36-Chip Corpus**: https://github.com/manvendersingh21/spec2driver
- **One-Shot Gemini Carbon Baseline (Fails `-D warnings` & `bus_sim` at line 632)**: https://github.com/manvendersingh21/hdc1080-gemini-oneshot
