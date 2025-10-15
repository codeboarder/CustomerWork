# Azure ExpressRoute Capacity Analysis Guide

This guide outlines Azure-native and complementary tools for capacity analysis on ExpressRoute, the key signals to track, and ready-to-use KQL to compute trends and percentiles.

## Tools to use

- ExpressRoute Insights (Network Insights)
  - What: Prebuilt dashboard of Availability (ARP/BGP), Throughput, Packet Drops, and Gateway metrics; includes linked peerings/gateways.
  - Why: Fast, visual capacity read across time windows.
  - Where: Azure Monitor > Insights > Network, or from your ExpressRoute circuit > Insights.

- Azure Monitor Metrics explorer
  - Circuits (Microsoft.Network/expressRouteCircuits)
    - Primary signals: `BitsInPerSecond`, `BitsOutPerSecond`
    - Saturation symptoms: `DroppedInBitsPerSecond`, `DroppedOutBitsPerSecond`
    - Stability context: `ArpAvailability`, `BgpAvailability`
    - Tip: Use ≥ 5-minute granularity for circuit metrics; split by peering/connection when available.
  - Gateways (Microsoft.Network/expressRouteGateways or VirtualNetworkGateways for ER)
    - Load: `ExpressRouteGatewayActiveFlows`, `ExpressRouteGatewayMaxFlowsCreationRate`
    - Headroom: `ExpressRouteGatewayCpuUtilization`, `ExpressRouteGatewayBitsPerSecond`
  - Ports (Direct) (Microsoft.Network/expressRoutePorts)
    - Status/throughput: `LineProtocol`, `PortBitsInPerSecond`, `PortBitsOutPerSecond`
    - Optics: `RxLightLevel`, `TxLightLevel`

- Log Analytics (Azure Monitor > Logs)
  - Tables: `AzureMetrics` (circuit/gateway/port metrics), `AzureDiagnostics` (BGP/route logs), Activity log
  - Why: 30–90 day trending, 95th percentile, correlation across resources; export to Workbooks/Power BI.

- Azure Monitor Workbooks/Dashboards
  - Build an ER Capacity workbook: throughput vs drops, BGP availability overlays, gateway flows/CPU, port health.

- Azure Monitor Alerts
  - Proactive notifications on utilization and drops.
  - Examples: `BitsOutPerSecond` > 80–90% sustained; `DroppedIn/OutBitsPerSecond` > 0 for N of M intervals; gateway CPU/flows spikes; port LineProtocol changes.

- Connection Monitor (Network Watcher)
  - E2E latency/loss/path tests to validate user impact during peaks.

- Traffic Analytics (NSG Flow Logs v2)
  - Per-5‑tuple flow analytics to identify top talkers/ports that drive peaks.

- Power BI or Grafana
  - Longer-term trending, percentiles, and seasonal patterns.

## Complementary checks

- Gateway SKU and FastPath
  - Verify selected SKU throughput headroom; enable FastPath where supported for improved data path performance.

- Provider/CE router telemetry
  - Interface counters, QoS, NetFlow/sFlow/IPFIX for a complete edge view.

## Signals to trend

- Utilization
  - `BitsInPerSecond`, `BitsOutPerSecond` (circuit and port where applicable)
  - 95th percentile over 30–90 days for sizing

- Saturation indicators
  - `DroppedInBitsPerSecond`, `DroppedOutBitsPerSecond` (rate limiting/bursts)
  - Gateway: `ExpressRouteGatewayCpuUtilization`, `Active Flows`, `Max Flows Creation Rate`
  - ER Direct: `LineProtocol`, `Rx/TxLightLevel`

- Health context
  - `ArpAvailability`, `BgpAvailability`
  - BGP route change frequency (gateway metric) and diagnostics

## KQL examples

- 30-day throughput with 95th percentile per circuit

```kusto
let win = 30d;
AzureMetrics
| where TimeGenerated > ago(win)
| where Namespace == "Microsoft.Network/expressRouteCircuits"
| where MetricName in ("BitsInPerSecond","BitsOutPerSecond")
| summarize P95 = percentile(Val, 95), Avg = avg(Val), Max = max(Val) by Resource, MetricName
| order by Resource asc, MetricName asc
```

- Weekly time series for peaks (5-minute bins)

```kusto
AzureMetrics
| where TimeGenerated > ago(7d)
| where Namespace == "Microsoft.Network/expressRouteCircuits"
| where MetricName in ("BitsInPerSecond","BitsOutPerSecond","DroppedInBitsPerSecond","DroppedOutBitsPerSecond")
| summarize Avg = avg(Val) by Resource, MetricName, bin(TimeGenerated, 5m)
| render timechart
```

- Gateway pressure view

```kusto
AzureMetrics
| where TimeGenerated > ago(14d)
| where Namespace has "expressroutegateways" or Namespace has "virtualnetworkgateways"
| where MetricName in ("ExpressRouteGatewayActiveFlows","ExpressRouteGatewayMaxFlowsCreationRate","ExpressRouteGatewayCpuUtilization")
| summarize Avg = avg(Val), P95 = percentile(Val,95) by Resource, MetricName, bin(TimeGenerated, 5m)
| render timechart
```

## Decision cues for upgrades/changes

- P95 utilization > 70–80% of circuit bandwidth over sustained periods
- Consistent non-zero `DroppedIn/OutBitsPerSecond` during peaks
- Gateway CPU/flow limits approached for SKU
- ER Direct port near capacity or optics anomalies
- Forecasted growth exceeds observed headroom

## References

- ExpressRoute Insights: [learn.microsoft.com/azure/expressroute/expressroute-network-insights](https://learn.microsoft.com/azure/expressroute/expressroute-network-insights)
- Monitor ExpressRoute (metrics/logs/analysis): [learn.microsoft.com/azure/expressroute/monitor-expressroute](https://learn.microsoft.com/azure/expressroute/monitor-expressroute)
- Circuits metrics: [microsoft-network-expressroutecircuits-metrics](https://learn.microsoft.com/azure/azure-monitor/reference/supported-metrics/microsoft-network-expressroutecircuits-metrics)
- Gateways metrics: [microsoft-network-expressroutegateways-metrics](https://learn.microsoft.com/azure/azure-monitor/reference/supported-metrics/microsoft-network-expressroutegateways-metrics)
- Ports metrics (Direct): [microsoft-network-expressrouteports-metrics](https://learn.microsoft.com/azure/azure-monitor/reference/supported-metrics/microsoft-network-expressrouteports-metrics)
- Rate limiting & dropped bits: [learn.microsoft.com/azure/expressroute/provider-rate-limit](https://learn.microsoft.com/azure/expressroute/provider-rate-limit)
