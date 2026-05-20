# AI-State Estimation Service — Technical Manual & Service Specification v1.0

**Author:** gridhound GmbH
**Version:** 1.0
**Last updated:** 24 Feb 2026

---

## 1. Business Context & Definitions

The AI-Driven State Estimation Service provides a high-resolution, real-time representation of the operational state of distribution grids. This service addresses the challenge of limited grid observability by using Artificial Intelligence to compute critical electrical parameters—such as voltage magnitudes, active and reactive power flows and currents—across all network components, including those without direct metering.

The service is designed for distribution system operators (DSOs) managing grids with increasing renewable energy penetration, bidirectional power flows and limited measurement infrastructure. By combining physical network models with AI-driven load/generation profile estimation, the service enables comprehensive grid observability even with sparse measurement coverage.

The service integrates with existing energy management systems or SCADA platforms to transform fragmented measurement data into coherent situational awareness, supporting operational decision-making, redispatch validation and grid planning.

### Key Terms

- **State Estimation (SE):** The process of calculating the most likely electrical state of the power grid (voltages, currents, power flows) at unmeasured nodes based on a limited set of measurements and a mathematical or AI model of the grid.
- **Grid Topology:** The structural definition of the electrical network, including line routes, impedances, transformer locations and electrical connectivity.
- **Observability:** The degree to which the internal states of the grid can be inferred from available measurements.
- **Profile Generation:** AI-based estimation of load/generation patterns for assets without real-time metering, using metadata (asset type, installed capacity, annual energy) and contextual data (weather, time-of-day).
- **Standard Load Profiles (SLP):** Standardised consumption patterns for customer groups (e.g. H0 for households, G0-G7 for commercial, L0-L2 for agricultural in Germany). Used when individual metering is unavailable.
- **RLM (Registrierende Leistungsmessung):** Metered load profile with time-series power measurements, typically required for larger consumers.

### 1.1 DSO Context

This service is intended for distribution system operators (DSOs) managing low-voltage (LV) and medium-voltage (MV) networks. DSOs face increasing complexity due to:

- High penetration of distributed energy resources (DER) causing bidirectional power flows
- Limited measurement infrastructure in LV networks
- Regulatory requirements for grid state monitoring (e.g. Redispatch 2.0, §14a EnWG in Germany)
- Need for real-time visibility to optimise flexibility dispatch

The service enables DSOs to:

- Monitor voltage stability and line loading dynamically across the entire network
- Validate grid constraints before dispatching flexible assets
- Detect and localise voltage quality issues
- Support investment planning with better understanding of actual grid utilisation

**Critical Success Factors:**

- Complete and accurate network topology data
- Sufficient measurement coverage at feeder/substation level
- Comprehensive asset metadata for profile-based estimation
- Historical measurement data for AI model training (6-12 months recommended)

---

## 2. Problem Statement

The objective is to deliver a production-grade AI service that estimates the electrical state of distribution grids in near real-time. The service must operate continuously, providing estimated values for voltage magnitudes, active/reactive power flows and currents for all network nodes, bridging the gap between sparse measurement points.

The service shall expose an interface to ingest diverse input data—including static topology, live measurements from SCADA/smart meters and contextual data—and return a complete "snapshot" of the grid state.

The estimation approach leverages a hybrid method combining:

1. Physical network modelling based on topology and impedances
2. AI-driven profile generation for unmeasured loads and generators using metadata and contextual inputs

**Functional Requirements:**

- Process measurement data with update cycles of 5-15 minutes (aligned with SCADA/smart meter intervals)
- Handle missing or incomplete data gracefully using historical profiles and weather-based inferences
- Provide confidence indicators for estimated values at unmeasured nodes
- Detect and flag data quality issues (outliers, stuck sensors, communication failures)

**Service Boundaries:** The service provides electrical state estimation only. It does NOT include:

- Asset thermal rating analysis or loading percentage calculations
- Congestion management recommendations or control decisions
- Forecasting of future grid states
- Direct control or actuation of grid assets

---

## 3. Data Description

### 3.1 Data Dictionaries

The inputs for this service are provided by the DSO and consist of network topology, measurement data and asset metadata. The following tables define the required and optional data fields.

#### Table 1: Grid Topology & Network Structure

*Source formats: SHP, GeoJSON, GeoPackage, XML(CIM). Represents the static physical structure.*

| Variable Category | Variable Name | Type | Unit | Description | Required |
|---|---|---|---|---|---|
| Node Definition | `node_id` | String | - | Unique identifier for grid nodes (busbars, junctions) | ✓ |
| Node Position | `node_latitude` | Numeric | Decimal Degrees | Geographic latitude of node | ✓ |
| Node Position | `node_longitude` | Numeric | Decimal Degrees | Geographic longitude of node | ✓ |
| Node Type | `node_type` | Enum | - | Type: busbar, junction, transformer_lv_side, customer_connection | ○ |
| Line Geometry | `line_geometry_wkt` | String | - | Geospatial line route (WKT format, LineString) | ✓ |
| Line Parameters | `line_impedance_R` | Numeric | Ω/km | Resistance per kilometre | ✓* |
| Line Parameters | `line_impedance_X` | Numeric | Ω/km | Reactance per kilometre | ✓* |
| Line Type | `cable_type` | String | - | Cable type designation (e.g. "NAYY 4x150") | ✓* |
| Transformer | `trafo_id` | String | - | Unique transformer identifier | ✓ |
| Transformer | `trafo_location` | String | Lat/Lon | Geographic position of transformer | ✓ |
| Transformer | `trafo_hv_node` | String | - | High-voltage side connection node | ✓ |
| Transformer | `trafo_lv_node` | String | - | Low-voltage side connection node | ✓ |
| Transformer | `trafo_voltage_ratio` | String | kV/kV | Voltage ratio, e.g. "10/0.4" for MV/LV | ✓ |

> **Legend:** ✓ = Required; ○ = Optional but recommended; ✓\* = Provide either `line_impedance_R/X` OR `cable_type`
>
> **Note:** Network connectivity is derived from line geometry endpoints matching node coordinates. Line length is calculated from geometry.

#### Table 2: Asset Metadata (for AI Profile Generation)

*Source: Utility asset registers, market master data registry (Marktstammdatenregister)*

| Variable Category | Variable Name | Type | Unit | Description | Required |
|---|---|---|---|---|---|
| Asset Identification | `asset_id` | String | - | Unique asset identifier | ✓ |
| Connection Point | `asset_node_id` | String | - | Node where asset is electrically connected | ✓ |
| Asset Classification | `asset_type` | Enum | - | Type: pv, chp, battery, heating_rod, heat_storage, generic_load, wallbox | ✓ |
| Capacity | `installed_power` | Numeric | kW | Nominal installed capacity (generation or consumption) | ✓ |
| Annual Energy | `annual_consumption` | Numeric | kWh/year | Annual energy consumption (for loads) | ○ |
| Annual Energy | `annual_generation` | Numeric | kWh/year | Annual energy generation (for generators) | ○ |
| PV Orientation | `pv_azimuth` | Numeric | degrees | Azimuth angle (0°=North, 90°=East, 180°=South, 270°=West) | ○ |
| PV Tilt | `pv_tilt` | Numeric | degrees | Tilt angle from horizontal (0°=flat, 90°=vertical) | ○ |
| Quantity | `asset_count` | Integer | - | Number of identical assets at this node | ○ |
| Load Profile Type | `profile_type` | Enum | - | Standard profile: H0 (household), G0-G7 (commercial), L0-L2 (agricultural), RLM (metered) | ○ |

> **Note:** PV orientation data (`pv_azimuth`, `pv_tilt`) improves generation profile accuracy but is typically not available in public registers. If unavailable, default assumptions are used. Profile types refer to German standard classifications; international deployments may use adapted classifications.

#### Table 3: Measurements (Electrical Time-Series Data)

*Source: SCADA, PQM (Power Quality Monitors), Smart Meters, Asset Controllers*

| Variable Category | Variable Name | Type | Unit | Description | Source |
|---|---|---|---|---|---|
| Timestamp | `timestamp_utc` | Timestamp | UTC | Measurement time | All |
| Feeder Voltage | `substation_voltage_L1` | Numeric | V | Voltage at transformer LV-side, phase L1 | Substation SCADA/PQM |
| Feeder Voltage | `substation_voltage_L2` | Numeric | V | Voltage at transformer LV-side, phase L2 (if available) | Substation SCADA/PQM |
| Feeder Voltage | `substation_voltage_L3` | Numeric | V | Voltage at transformer LV-side, phase L3 (if available) | Substation SCADA/PQM |
| Feeder Power | `substation_p_active` | Numeric | kW | Total active power at feeder (positive = export/generation direction) | Substation SCADA/PQM |
| Feeder Power | `substation_q_reactive` | Numeric | kVAr | Total reactive power at feeder | Substation SCADA/PQM |
| Downstream (optional) | `smartmeter_p_active` | Numeric | kW | Active power at customer smart meter | Smart Meter (LV) |
| Downstream (optional) | `smartmeter_q_reactive` | Numeric | kVAr | Reactive power (if available) | Smart Meter (LV) |
| Downstream (optional) | `line_voltage` | Numeric | V | Voltage at line measurement point | Line Sensor (MV) |
| Downstream (optional) | `line_p_active` | Numeric | kW | Active power at line measurement point | Line Sensor (MV) |
| Downstream (optional) | `line_q_reactive` | Numeric | kVAr | Reactive power at line measurement point | Line Sensor (MV) |
| Asset-Level (optional) | `asset_p_active` | Numeric | kW | Active power of specific asset | Asset Controller/Gateway |
| Asset-Level (optional) | `asset_q_reactive` | Numeric | kVAr | Reactive power of specific asset | Asset Controller/Gateway |

> **Note on Three-Phase vs Single-Phase:**
> - Three-phase computation requires voltage and power measurements for all three phases (L1, L2, L3) across all measurement points
> - Single-phase computation (symmetrical model) used when only single-phase or aggregated measurements available
> - In practice, most deployments use single-phase computation due to heterogeneous measurement infrastructure
>
> **Minimum Measurement Requirements:**
> - Mandatory: Feeder/substation measurements (voltage + P/Q) at all MV/LV transformer stations
> - Recommended: Downstream measurements for non-H0 loads (commercial/industrial without standard profiles)

#### Table 4: Environmental & Contextual Inputs

*Source: Weather stations, derived from measurement timestamp*

| Variable | Type | Unit | Description | Impact |
|---|---|---|---|---|
| `global_irradiance` | Numeric | W/m² | Global horizontal irradiance for PV estimation | High (for PV-heavy grids) |
| `ambient_temp` | Numeric | °C | Ambient temperature | Medium (affects load patterns) |

> **Note:** Time-of-day and calendar context (weekday/weekend, public holidays) are derived from the measurement timestamp.

---

## 4. Analytics, Scope & Update Frequency

### Scope

The service operates on the distribution network topology provided by the DSO. Network scope is defined by:

- **Voltage Levels:** Low Voltage (LV, typically 230/400V) and Medium Voltage (MV)
- **Typical Network Size:** 50-500 nodes, up to 1000 line segments (larger networks can be accommodated)
- **Topology Types:** Radial and meshed networks supported
- **Geographic Extent:** As defined by provided topology files (no fixed geographic boundary)

**Prerequisites for Service Operation:**

- Complete network topology with valid connectivity and impedance data
- Feeder measurements at all transformer stations (voltage + active/reactive power)
- Asset metadata for unmeasured loads/generators (type, capacity, annual energy)
- Historical measurement data for AI model training (6-12 months recommended)

### Update Frequency

**Near Real-Time Operation:**

- **Nominal Update Cycle:** 5-15 minutes
- **Trigger:** Arrival of new measurement data from SCADA/smart meter systems
- **Processing Time:** Typically 2-8 seconds (depends on network size)
- **Total Latency:** From measurement timestamp to result availability: typically < 10 minutes

**Supported Modes:**

- **Periodic:** Automatic computation on fixed intervals (5, 10 or 15 minutes)
- **Event-Driven:** Triggered by measurement data arrival
- **On-Demand:** Manual API request for immediate computation

### Output Format

For each estimation cycle, the service returns a `GridState` object containing:

```
GridState
├── timestamp_utc: ISO-8601 timestamp of measurement data
├── computation_time_ms: Processing duration in milliseconds
├── NodeStates: Array of node-level estimates
│   ├── node_id: Node identifier
│   ├── voltage_magnitude: Estimated voltage (V)
│   ├── voltage_angle: Estimated voltage angle (degrees)
│   ├── confidence_level: Estimation confidence (0.0-1.0)
│   └── data_source: "measured" | "estimated"
├── BranchFlows: Array of line segment estimates
│   ├── branch_id: Line identifier
│   ├── p_active_flow: Active power flow (kW)
│   ├── q_reactive_flow: Reactive power flow (kVAr)
│   ├── current_magnitude: Current (A)
│   └── direction: "forward" | "reverse"
└── QualityIndicators
    ├── measurement_coverage_percent: Percentage of nodes with measurements
    └── convergence_status: "converged" | "partially_converged" | "failed"
```

**Data Formats:** Primary: JSON (via REST API); Alternative: CSV (time-series export), Parquet (bulk historical data).

---

## 5. Evaluation Protocols & Metrics

### 5.1 Data Usage & Validation Strategy

The service is designed to adapt to available measurement infrastructure. Validation and performance assessment follow these principles:

**Training & Calibration:**
- AI profile models are trained on historical measurement data (minimum 6-12 months)
- Training data must cover seasonal variations and diverse operating conditions
- Model retraining performed quarterly or when validation accuracy degrades

**Validation Protocol:**
- A subset of available measurements (typically 10-20%) is withheld during operation as validation ground truth
- Estimated values at withheld measurement points are compared against actual measurements
- Validation performed continuously during operation

**Data Quality Management:**
- Automatic detection of sensor failures, stuck values and communication outages
- Outlier detection using statistical methods (3-sigma threshold)
- Topology validation to detect mismatches between model and reality

**Handling Data Gaps:**
- Service continues operation with up to 30% missing measurement data
- Missing feeder measurements trigger alerts but do not halt computation
- Extended outages (>1 hour) use last-known-good measurements with degraded confidence

### 5.2 Service Evaluation Metrics & KPIs

The service is evaluated on computational performance and estimation quality. Specific accuracy targets are established project-specifically based on network characteristics and available measurement infrastructure.

**Computational Performance Metrics:**

| Metric | Typical Range | Measurement Method |
|---|---|---|
| Response Time (p50) | 1-4 seconds | Time from API request to response delivery |
| Response Time (p95) | 2-8 seconds | 95th percentile response time |
| Throughput | 10-20 requests/minute | Concurrent request handling capacity |
| Convergence Rate | >95% | Percentage of successful solver convergence |

**Estimation Quality Indicators:**

Accuracy varies significantly based on:

- Measurement coverage density
- Asset metadata completeness
- Network complexity and topology quality
- Balance of load types (H0 vs. commercial/industrial)

Concrete accuracy metrics (e.g. voltage MAE, power flow MAPE) are established during the pilot phase based on validation datasets specific to each deployment.

**Quality Assurance:**
- Each estimation includes per-node confidence scores
- Data quality flags for detected anomalies
- Convergence status indicator
- Measurement coverage percentage

---

## 6. Deliverables & Submissions

### 6.1 Deliverable Reports

> **IMPORTANT NOTE:** The timelines below reflect gridhound's processing and delivery time once all required data is available. Based on experience from pilot projects (e.g. §14a EnWG deployments), customer data delivery typically requires 6-12 months due to internal processes, data extraction from legacy systems and stakeholder coordination. Actual project duration depends heavily on customer data readiness and gridhound's current capacity.

**Pre-Service Deliverable — Service Setup & Configuration Report**

- **Submitted:** Prior to service start (after data reception)
- **Content:**
  - Network topology validation report (connectivity, impedances, completeness)
  - Measurement interface specification and integration documentation
  - Initial model calibration results using historical data
  - API documentation and authentication setup
  - Identified data quality issues and remediation recommendations
- **gridhound Processing Time:** 2-4 weeks from receipt of complete data
- **Customer Prerequisites:** Complete network topology (validated and quality-checked), historical measurement datasets (6-12 months), access credentials for live data feeds, IT infrastructure provisioned

**Intermediate Deliverable — Interim Performance & Operations Report**

- **Submitted:** At agreed midpoint of pilot phase (typically 4-8 weeks into operation)
- **Content:**
  - Validation accuracy metrics on withheld measurement points
  - Identification of systematic data quality issues
  - Model performance assessment under various operating conditions
  - Recommended improvements (additional sensors, metadata corrections, topology updates)
  - Operational statistics (uptime, processing times, convergence rates)

**Final Deliverable — Final Evaluation & Handover Report**

- **Submitted:** At end of pilot/service period
- **Content:**
  - Final accuracy statistics across full evaluation period
  - Comparison of performance across different network segments and operating conditions
  - Lessons learned and best practices
  - Recommendations for scaling to additional network areas
  - User documentation and training materials
  - Handover procedures for ongoing operation

### 6.2 Technical Specifications & Submissions

**Service Interface Documentation**
- REST API specification (endpoints, request/response formats, authentication)
- Error codes and handling procedures
- Rate limiting and performance characteristics

**Deployment Artifacts**
- Docker container or equivalent containerisation
- Deployment guide for on-premise or cloud infrastructure
- Infrastructure requirements specification (CPU, RAM, storage, network)
- Configuration templates and environment setup

**Integration Components**
- **Currently Available:** REST API with JSON payloads
- **Can be Implemented (Project-Specific):**
  - SCADA/EMS protocol adapters (OPC-UA, Modbus TCP)
  - Smart Meter Gateway interfaces (BSI TR-03109 compliant)
  - File-based batch processing (CSV/JSON via SFTP)
  - Dashboard integration (Grafana, custom visualisation)

**Data & Model Artifacts**
- Topology import/validation scripts
- Trained AI model files (for profile generation)
- Configuration files for network parameters
- Historical data processing pipeline

**Security & Compliance Documentation**
- Data privacy measures (encryption, access control)
- Compliance with relevant standards (BSI TR-03109 for smart meter data, GDPR)
- Audit logging and monitoring setup
- Security update and patch management procedures

---

**Document Control:**
Version 1.0 | Last updated: 05 Feb 2026 | CTO gridhound GmbH
