# Oviedo Local Police Contact Search Script

## Description
This script searches and retrieves contact data and reference persons from the Oviedo Local Police. Available in two versions:

### .NET Windows Version
- Technology: C# .NET
- Platform: Windows
- Execution: `dotnet run` or compiled Windows application

### Java Linux Version
- Technology: Java
- Platform: Linux/Mac
- Requirement: Java 21 or higher

## Features
- Search on the official Oviedo Local Police website
- Extract address, phone, email and schedule
- Search for reference persons (inspectors, officers)
- Alternative search using search engines
- Results saved in JSON format

## Installation and Use

### .NET Windows Version
1. Ensure .NET 10 is installed
2. Run: `dotnet run` or execute the compiled application
3. Results will be saved in `contacto_policia_oviedo.json`

### Java Linux Version
1. Ensure Java 21 is installed
2. Run: `mvn exec:java` or execute the compiled JAR
3. Results will be saved in `contacto_policia_oviedo.json`

## Oviedo Local Police Contact Information
- **Main Phone**: +34 985 113 477
- **Email**: —
- **Address**: Edificio de Seguridad Ciudadana, Calle Camino Rubín 39, Oviedo
- **Schedule**: Monday-Friday 8:00-15:00
- **Named reference persons**: none published in the official source consulted (no invented data).
- **Fuente**: https://www.oviedo.es/vive/seguridad-ciudadana/policia-local

## Script Output
The script generates a `contacto_policia_oviedo.json` file with the following structure:
```json
{
  "source": "URL or data source",
  "address": "Police station address",
  "phone": "Phone number",
  "email": "Email address",
  "schedule": "Opening hours",
  "references": [
    {"name": "Name", "role": "Role", "phone": "Phone"}
  ]
}
```

## Limitations
- The official website structure may change
- The script includes as fallback the verified data published on the official source (no invented data)
- It is recommended to verify information with official sources