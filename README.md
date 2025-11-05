# Volcanic Ash Airspace Cover

A parametric insurance system for aviation and logistics disruptions caused by volcanic ash plumes. This project provides smart contracts for monitoring, assessing, and compensating for airspace restrictions and operational delays.

## Overview

Volcanic ash clouds pose significant risks to aviation, causing flight cancellations, diversions, and airport closures. This system provides automated parametric coverage through blockchain-based smart contracts that trigger payouts based on objective measurements of ash concentration, airspace overlap, and operational disruptions.

## System Components

### 1. Ash Concentration Oracle
**Contract:** `ash-concentration-oracle.clar`

Integrates satellite ash detection data and atmospheric dispersion models to provide real-time ash concentration fields. This contract:
- Records ash concentration measurements at specific coordinates
- Maintains historical ash plume data
- Provides concentration thresholds for aviation safety
- Tracks ash cloud extent and movement patterns

### 2. Flight Corridor Overlap
**Contract:** `flight-corridor-overlap.clar`

Calculates 3D spatial overlap between ash plumes and scheduled flight corridors. This contract:
- Maps flight corridors in 3D space (latitude, longitude, altitude)
- Determines intersection volumes with ash clouds
- Assesses severity based on concentration and exposure duration
- Identifies affected routes and flight levels

### 3. Airport Operability Index
**Contract:** `airport-operability-index.clar`

Evaluates airport operational capacity based on ash-related factors:
- Runway visibility measurements
- Ashfall depth accumulation
- Estimated cleanup time requirements
- Operational readiness scoring

### 4. Disruption Payouts
**Contract:** `disruption-payouts.clar`

Manages parametric insurance payouts based on objective disruption metrics:
- Airspace restriction levels
- Flight delay thresholds
- Airport closure duration
- Automated claim processing and payout execution

## How It Works

1. **Monitoring**: Satellite and ground-based sensors detect volcanic ash emissions
2. **Assessment**: Smart contracts calculate ash concentration, corridor overlap, and airport impacts
3. **Trigger**: When predefined parametric thresholds are exceeded, payout conditions are met
4. **Execution**: Automated compensation is distributed to policyholders

## Use Cases

- **Airlines**: Coverage for flight cancellations and diversions
- **Airports**: Compensation for operational disruptions and cleanup costs
- **Logistics**: Protection against cargo delivery delays
- **Tourism**: Coverage for travel disruption losses

## Technical Stack

- **Language**: Clarity (Stacks blockchain)
- **Framework**: Clarinet
- **Testing**: Clarinet unit tests
- **Deployment**: Stacks mainnet/testnet

## Key Features

- ✅ Parametric triggers (no claims adjusters needed)
- ✅ Transparent, immutable records
- ✅ Real-time ash monitoring integration
- ✅ Automated payout execution
- ✅ 3D spatial analysis of airspace impacts
- ✅ Multi-factor operability assessment

## Development

### Prerequisites
- Clarinet installed
- Node.js and npm
- Git

### Setup
```bash
git clone <repository-url>
cd Volcanic-Ash-Airspace-Cover
clarinet check
```

### Testing
```bash
clarinet test
```

### Contract Verification
```bash
clarinet check
```

## Data Sources

- Satellite ash detection (MODIS, VIIRS, Himawari)
- Volcanic Ash Advisory Centers (VAAC)
- Atmospheric dispersion models (HYSPLIT, NAME)
- Airport operational data
- Flight tracking systems

## Safety Thresholds

Based on ICAO volcanic ash guidelines:
- **Low contamination**: < 2 mg/m³
- **Medium contamination**: 2-4 mg/m³
- **High contamination**: > 4 mg/m³

## License

MIT License

## Contributing

Contributions welcome. Please submit pull requests with tests and documentation.

## Contact

For questions or support, please open an issue in this repository.
