# Welcome to Batcontrol Documentation! 🔋

Batcontrol is an intelligent battery management system that optimizes your home battery usage based on dynamic electricity pricing, solar forecasts, and consumption patterns. This documentation will guide you through setup, configuration, and integration with your home energy system.

## 🚀 Getting Started

### New to Batcontrol?
- **[How Batcontrol Works](How-batcontrol-works)** - Understand the system architecture and logic
- **[Main Configuration](Batcontrol-Configuration)** - Basic system settings and logging

### Quick Setup Guide
1. Start with the [Main Configuration](Batcontrol-Configuration) for basic system settings
2. Configure your [Inverter](Inverter-Configuration) (Fronius GEN24, Fronius Modbus, or MQTT supported)
3. Set up [Dynamic Tariff Provider](Dynamic-tariff-provider) for pricing data
4. Configure [Solar Forecast](Solar-Forecast) for PV predictions
5. Set up [Consumption Forecast](Consumption-forecast) for load predictions

## ⚙️ Core Configuration

### Essential Components
| Component | Description | Documentation |
|-----------|-------------|---------------|
| **Inverter** | Connect to your battery inverter | [Inverter Configuration](Inverter-Configuration) |
| **Dynamic Tariff** | Get real-time electricity prices | [Dynamic Tariff Provider](Dynamic-tariff-provider) |
| **Solar Forecast** | Predict solar energy production | [Solar Forecast](Solar-Forecast) |
| **Consumption Forecast** | Predict energy consumption | [Consumption-forecast) |

### Battery Control Logic
| Feature | Description | Documentation |
|---------|-------------|---------------|
| **Basic Control** | Simple price-based charging/discharging | [Main Configuration](Batcontrol-Configuration) |
| **Expert Mode** | Advanced control with custom logic | [Battery Control Expert](battery_control_expert) |
| **Price Calculations** | How price differences are calculated | [Price Difference Calculation](Price-difference-calcualtion) |

## 🔌 Integrations

### External Systems
| Integration | Purpose | Documentation |
|-------------|---------|---------------|
| **EVCC** | Electric vehicle charging coordination | [EVCC Connection](evcc-connection) |
| **MQTT/Home Assistant** | Home automation integration | [MQTT API](MQTT-API) |

## 📋 Configuration Reference

### Supported Hardware
- **Inverters**: Fronius GEN24 series, Fronius Modbus TCP, MQTT inverter bridge
- **Dynamic Tariff Providers**: aWATTar, Tibber, EVCC integration, 2 Tariff Providers like Octopus
- **Solar Forecast**: Forecast.Solar, Solar-Prognose.de, EVCC integration
- **Consumption Forecast**: CSV-based load profiles

### File Structure
```
config/
├── batcontrol_config.yaml     # Main configuration file
├── load_profile.csv           # Consumption patterns (optional)
└── grafana-overview.json      # Grafana dashboard (optional)
```

## 🛠️ Advanced Topics

### Expert Features
- **[Battery Control Expert](battery_control_expert)** - Advanced control algorithms
- **[Price Difference Calculation](Price-difference-calcualtion)** - Custom pricing logic
- **[MQTT API](MQTT-API)** - Complete API reference for home automation

### Monitoring & Debugging
- **[Main Configuration](Batcontrol-Configuration)** - Logging and debugging options
- **MQTT Topics** - Real-time monitoring via MQTT

## 💡 Tips for Success

1. **Start Simple**: Begin with basic configuration and add integrations gradually
2. **Monitor Logs**: Enable debug logging during initial setup
3. **Test Incrementally**: Verify each component before adding the next
4. **Check Compatibility**: Ensure your inverter model is supported
5. **Backup Settings**: Keep copies of working configurations

## 🆘 Need Help?

- Check the specific configuration page for your component
- Enable debug logging to troubleshoot issues
- Verify network connectivity for external API services
- Ensure correct timezone settings for accurate time-based operations

---

📝 **Documentation Status**: This wiki is actively maintained and updated regularly. If you find outdated information or need additional details, please check the latest version or report issues.

🔗 **Project Repository**: [GitHub - Batcontrol](https://github.com/muexxl/batcontrol)
