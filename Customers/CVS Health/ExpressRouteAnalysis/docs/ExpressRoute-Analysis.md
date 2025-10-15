# Azure ExpressRoute Metrics and Flow Analysis

This guide summarizes practical ways to analyze Azure ExpressRoute health and performance, including TCP flows (at a count/rate level) and dropped packets. It captures portal locations, key metrics, ready-to-use KQL, alert ideas, and authoritative references.

---

## What to use and when

- Azure Monitor: Network Insights (ExpressRoute Insights)
  - Prebuilt dashboard with Availability (ARP/BGP), Throughput (BitsIn/Out), Packet Drops (Dropped bits), and Gateway metrics.
  - Linked resources (gateways, peerings) for quick drill-down.
  - Doc: [Azure ExpressRoute Insights](https://learn.microsoft.com/azure/expressroute/expressroute-network-insights)

- Metrics explorer (Azure Monitor > Metrics)
  - ExpressRoute circuits: ARP/BGP availability, throughput, dropped bits.
  - ExpressRoute gateways: Active Flows, Flows Creation Rate, CPU, bits/packets per second.
  - ExpressRoute ports (Direct): LineProtocol/AdminState, bits per second, optics (Rx/TxLightLevel).
  - Tip: Use time granularity 5 minutes or greater for circuit metrics.

- Log Analytics (Azure Monitor > Logs)
  - AzureMetrics table for circuit metrics; AzureDiagnostics for BGP/route events; Activity log for subscription events.
  - Great for correlation, workbooks, and exporting.

- Connection Monitor (Network Watcher)
  - End-to-end loss/latency/path tests across ExpressRoute paths; ideal to validate impact during drop/flow anomalies.

- Workbooks/Dashboards/Grafana/Power BI
  - Build composite views for NOC/SRE.

---

## Key metrics and where to find them

- ExpressRoute circuits (Microsoft.Network/expressRouteCircuits)
  - Availability: `ArpAvailability`, `BgpAvailability` (Percent, Avg)
  - Traffic: `BitsInPerSecond`, `BitsOutPerSecond`
  - Circuit QoS: `DroppedInBitsPerSecond` (REST: `QosDropBitsInPerSecond`), `DroppedOutBitsPerSecond` (REST: `QosDropBitsOutPerSecond`)
  - Ref: [ExpressRoute circuits metrics](https://learn.microsoft.com/azure/azure-monitor/reference/supported-metrics/microsoft-network-expressroutecircuits-metrics)

- ExpressRoute gateways (Microsoft.Network/expressRouteGateways / virtualNetworkGateways for ER)
  - Flow load: `ExpressRouteGatewayActiveFlows`, `ExpressRouteGatewayMaxFlowsCreationRate`
  - Performance: `ExpressRouteGatewayCpuUtilization`, `ErGatewayConnectionBitsInPerSecond`, `ErGatewayConnectionBitsOutPerSecond`
  - Ref: [ExpressRoute gateways metrics](https://learn.microsoft.com/azure/azure-monitor/reference/supported-metrics/microsoft-network-expressroutegateways-metrics)

- ExpressRoute ports (Direct) (Microsoft.Network/expressRoutePorts)
  - Status/traffic: `LineProtocol`, `AdminState`, `PortBitsInPerSecond`, `PortBitsOutPerSecond`
  - Optics: `RxLightLevel`, `TxLightLevel`
  - Ref: [ExpressRoute ports metrics](https://learn.microsoft.com/azure/azure-monitor/reference/supported-metrics/microsoft-network-expressrouteports-metrics)

- Rate limiting, bursts, and dropped bits
  - Use `DroppedInBitsPerSecond` / `DroppedOutBitsPerSecond` + BitsIn/Out to detect QoS drops and bandwidth pressure.
  - Bursty traffic can cause drops even when average throughput is below configured bandwidth.
  - Ref: [About rate limiting for ExpressRoute circuits](https://learn.microsoft.com/azure/expressroute/provider-rate-limit)

---

## Ready-to-use KQL (Log Analytics)

> Note: Enable diagnostic settings/metrics export where required. Circuit metrics are available in `AzureMetrics`; BGP/route diagnostics land in `AzureDiagnostics`.

- Throughput and dropped bits trend

```kusto
AzureMetrics
| where ResourceProvider == "MICROSOFT.NETWORK"
| where Namespace == "Microsoft.Network/expressRouteCircuits"
| where MetricName in ("BitsInPerSecond", "BitsOutPerSecond", "DroppedInBitsPerSecond", "DroppedOutBitsPerSecond")
| summarize AvgValue = avg(Val), MinValue = min(Val), MaxValue = max(Val) by MetricName, bin(TimeGenerated, 5m), Resource
| order by TimeGenerated asc
```

- ARP/BGP availability

```kusto
AzureMetrics
| where Namespace == "Microsoft.Network/expressRouteCircuits"
| where MetricName in ("ArpAvailability","BgpAvailability")
| summarize AvgPct = avg(Val) by MetricName, bin(TimeGenerated, 5m), Resource
| render timechart
```

- Quick throughput view

```kusto
AzureMetrics
| where MetricName == "BitsInPerSecond" or MetricName == "BitsOutPerSecond"
| summarize AvgBps = avg(Val) by MetricName, bin(TimeGenerated, 5m), Resource
| render timechart
```

- BGP diagnostics snapshot (if enabled)

```kusto
AzureDiagnostics
| where ResourceType == "EXPRESSROUTECIRCUITS"
| where TimeGenerated > ago(12h)
| project TimeGenerated, OperationName, Level, network_s, path_s, ResourceId
| order by TimeGenerated desc
```

---

## Suggested alerts (thresholds to tune per environment)

- Circuit QoS drops
  - Signal: `DroppedInBitsPerSecond` or `DroppedOutBitsPerSecond` Average > 0 for N out of M intervals
  - Pair with `BitsInPerSecond`/`BitsOutPerSecond` near bandwidth to confirm rate limiting

- Routing availability
  - `ArpAvailability` < 100% or `BgpAvailability` < 100% for consecutive periods

- Gateway pressure
  - `ExpressRouteGatewayActiveFlows` above baseline P95 for ≥15 min
  - `ExpressRouteGatewayMaxFlowsCreationRate` spikes vs historical baseline
  - `ExpressRouteGatewayCpuUtilization` sustained high

- ExpressRoute Direct ports
  - `LineProtocol` transitions or sustained down
  - `RxLightLevel`/`TxLightLevel` outside normal optics range (vendor-specific guidance)

---

## Flow-level visibility options

- Gateway flow counters
  - `Active Flows` and `Max Flows Creation Rate` indicate current flow load and churn; great for capacity/scale observations.
  - Not per-5‑tuple; use NSG Flow Logs or Azure Firewall for deep forensics.

- NSG Flow Logs v2 + Traffic Analytics
  - Per-5‑tuple flow records for VNet workloads; find top talkers/ports correlated with drops/throughput spikes.

- Azure Firewall logs (if deployed)
  - Rich allowed/denied and application insights on flows in the path.

- Provider/CE router telemetry
  - Interface errors, drops, QoS policies on the non-Azure side to correlate root causes.

---

## Portal steps quick reference

- ExpressRoute Insights: ExpressRoute circuit → Insights → View detailed metrics (Availability, Throughput, Packet Drops, Gateway)
- Metrics explorer: Azure Monitor → Metrics → Select appropriate Resource type (Circuits, Gateways, Ports)
- Logs: ExpressRoute circuit → Logs (or Azure Monitor → Logs to query across resources)
- Connection Monitor: Network Watcher → Connection Monitor → Create test between on-prem agent and Azure endpoint

---

## References

- ExpressRoute Insights: [learn.microsoft.com/azure/expressroute/expressroute-network-insights](https://learn.microsoft.com/azure/expressroute/expressroute-network-insights)
- Monitor ExpressRoute (metrics/logs/analysis): [learn.microsoft.com/azure/expressroute/monitor-expressroute](https://learn.microsoft.com/azure/expressroute/monitor-expressroute)
- Circuits metrics: [microsoft-network-expressroutecircuits-metrics](https://learn.microsoft.com/azure/azure-monitor/reference/supported-metrics/microsoft-network-expressroutecircuits-metrics)
- Gateways metrics: [microsoft-network-expressroutegateways-metrics](https://learn.microsoft.com/azure/azure-monitor/reference/supported-metrics/microsoft-network-expressroutegateways-metrics)
- Ports metrics (Direct): [microsoft-network-expressrouteports-metrics](https://learn.microsoft.com/azure/azure-monitor/reference/supported-metrics/microsoft-network-expressrouteports-metrics)
- Rate limiting & dropped bits: [learn.microsoft.com/azure/expressroute/provider-rate-limit](https://learn.microsoft.com/azure/expressroute/provider-rate-limit)
