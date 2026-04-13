> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: infernet-dev
description: "InferNet — AI Inference Network. Distributed AI inference across home infrastructure (server, desktop, laptop). Manage local LLM deployment, route requests based on model capability and hardware capacity, track inference costs vs cloud APIs. Manage nodes, deploy models, route intelligently, monitor performance, compare costs, scale strategically. MANDATORY TRIGGERS: Building distributed inference, AI model deployment, local LLM management, cost comparison (local vs cloud), inference routing, hardware utilization, 'how do I run models locally', inference optimization, multi-node coordination, or building infrastructure for home AI deployment."
---

## InferNet: AI Inference Network

### Core Purpose
InferNet is Jordan's original "AI Inference Network" idea realized—a distributed inference coordinator for home infrastructure. Instead of always calling cloud APIs (OpenAI, Anthropic), route inference requests to the optimal compute node: local GPU when fast response is available, cloud API when local is overloaded, edge compute when latency matters. Manage which models run where, track real-time costs (local electricity/depreciation vs cloud per-token pricing), auto-scale based on usage patterns, and learn which tasks benefit from local vs cloud inference.

### Value Proposition
- **Cost Optimization**: Local inference is free after hardware investment; cloud is per-token. Know when local is cheaper.
- **Privacy**: Sensitive data stays on-device. No API calls for confidential information.
- **Low Latency**: Local models respond instantly; cloud has network round-trip time.
- **Intelligent Routing**: Don't pick yourself—let the system choose optimal node.
- **Elastic Scaling**: Burst to cloud when local hardware maxes out.

---

## 6 Intelligence Engines

### 1. Node Discovery Engine
**Purpose**: Detect and register inference nodes on the network. Track GPU specs, VRAM, supported models, current load.

**Data Model**:
```python
class InferenceNode(Base):
    __tablename__ = "inference_nodes"
    id: str = Column(String, primary_key=True)
    node_name: str  # "home-server", "gaming-pc", "macbook-pro"
    node_type: str  # "server", "desktop", "laptop", "edge_device"
    discovery_method: str  # "manual_registration", "auto_discovery", "webhook"
    hardware_specs: dict  # {cpu, gpu, vram_gb, storage_gb, memory_gb}
    gpu_details: dict  # {model, vram_gb, cuda_capable, supported_precision}
    supported_models: list[str]  # Which models can run on this node
    availability: str  # "always_on", "scheduled", "on_demand"
    network_latency_ms: float  # Avg latency to this node
    last_heartbeat: datetime
    status: str  # "online", "offline", "degraded"

class NodeCapacity(Base):
    __tablename__ = "node_capacity"
    id: str = Column(String, primary_key=True)
    node_id: str
    model_name: str  # Which model this capacity is for
    max_concurrent_requests: int
    throughput_tokens_per_sec: float
    latency_p50_ms: float
    latency_p95_ms: float
    vram_required_gb: float
    batch_size_optimal: int

class NodeMetrics(Base):
    __tablename__ = "node_metrics"
    id: str = Column(String, primary_key=True)
    node_id: str
    timestamp: datetime
    current_load_percent: float
    active_requests: int
    throughput_current: float  # tokens/sec right now
    temperature_celsius: float
    power_draw_watts: float
    vram_used_percent: float
    disk_io_percent: float
```

**Implementation**:
- **Manual Registration**: User explicitly registers each node
  - Name it (home-server, gaming-pc)
  - Provide specs (GPU model, VRAM, CPU, storage)
  - List supported models
- **Auto-Discovery**: Periodically scan network for inference services
  - Broadcast discovery packets
  - Listen for responses from nodes running inference service
  - Auto-populate discovered nodes (user confirms)
- **Health Monitoring**: Regular heartbeat checks
  - Node responds with current specs, load, available capacity
  - If no response → mark as offline
  - If degraded response → warn about potential issues
- **Capacity Profiling**: Benchmark each node+model combination
  - How many tokens/sec can this node handle with this model?
  - What's the latency at p50, p95, p99?
  - How much VRAM does it actually need?
- **Real-Time Monitoring**: Dashboard of all nodes
  - Which are online/offline?
  - What's the current load on each?
  - Temperature, power draw, resource utilization

**User Coaching Example**:
```
INFERNET NODE INVENTORY:

Node 1: home-server (Always On)
✓ CPU: Intel i7-11700K | RAM: 64GB | Storage: 2TB NVMe
✓ GPU: RTX 3090 (24GB VRAM) | Status: ONLINE
✓ Network latency: 2ms (local network)
✓ Current load: 35% | Active requests: 2/6

Supported models:
- Llama 2 70B: ✓ (20.5GB VRAM, 180 tokens/sec)
- Mistral 7B: ✓ (7.2GB VRAM, 420 tokens/sec)
- Claude (via API): ✓ (routing, uses cloud)
- GPT-4 (via API): ✓ (routing, uses cloud)

Capacity headroom: 65% available (can handle 4 more concurrent requests)
Temperature: 72°C (good) | Power: 220W

---

Node 2: gaming-pc (Scheduled 8pm-11pm)
✓ CPU: Ryzen 5800X | RAM: 32GB | Storage: 1TB SSD
✓ GPU: RTX 4070 (12GB VRAM) | Status: OFFLINE (scheduled online 8pm)
✓ Network latency: 5ms (WiFi)
✓ Planned online time: 20:00-23:00 daily

Supported models:
- Llama 2 13B: ✓ (11.8GB VRAM, 200 tokens/sec)
- Mistral 7B: ✓ (7.2GB VRAM, 360 tokens/sec)

Note: Available evenings only. Great for batch processing jobs.

---

Node 3: macbook-pro (On Demand)
✓ CPU: Apple M3 Max | RAM: 24GB unified memory
✓ GPU: Apple M3 GPU (10-core) | Status: OFFLINE (on demand)
✓ Network latency: 8ms (WiFi)
✓ Availability: User's laptop, powers on as needed

Supported models:
- Mistral 7B: ✓ (Metal backend, 180 tokens/sec)
- ORCA Mini: ✓ (45 tokens/sec)
- Local embedding models: ✓ (fast)

Note: Low power consumption, good for edge tasks. Slower than GPUs.

---

NETWORK TOPOLOGY:
[Home Router] ←→ home-server (2ms)
              ←→ gaming-pc (5ms)
              ←→ macbook-pro (8ms)

All nodes on local network. Minimal latency. No cloud round-trip needed.

---

CAPACITY PLANNING:
If all nodes online, total concurrent capacity:
- Llama 70B: 2 concurrent (home-server only)
- Llama 13B: 4 concurrent (home-server + gaming-pc)
- Mistral 7B: 8 concurrent (all nodes)

Typical evening usage requires 2-3 concurrent requests → plenty of headroom
```

---

### 2. Smart Routing Engine
**Purpose**: Route requests to optimal node based on model requirements, current load, latency, cost preference.

**Data Model**:
```python
class RoutingPolicy(Base):
    __tablename__ = "routing_policies"
    id: str = Column(String, primary_key=True)
    policy_name: str  # "minimize_cost", "minimize_latency", "balanced", "prefer_local"
    routing_rules: list[dict]  # [{condition, action}]
    preferred_nodes: list[str]  # Which nodes to prefer
    fallback_strategy: str  # What if preferred node is overloaded?
    cost_threshold: float  # Max cost before switching strategy

class RoutingDecision(Base):
    __tablename__ = "routing_decisions"
    id: str = Column(String, primary_key=True)
    request_id: str
    model_requested: str
    routing_policy: str  # Which policy was used
    nodes_considered: list[dict]  # [{node, capability, cost, latency}]
    selected_node: str
    decision_reasoning: str
    estimated_cost: float
    estimated_latency_ms: float
    actual_latency_ms: float
    actual_cost: float
    success: bool

class LoadBalancingState(Base):
    __tablename__ = "load_balancing_state"
    id: str = Column(String, primary_key=True)
    timestamp: datetime
    node_loads: dict  # {node_id: current_load_percent}
    next_request_routing: dict  # How next request will be routed
    bottleneck_node: Optional[str]  # Which node is constraining throughput
    estimated_queue_time_ms: float
```

**Implementation**:
- **Request Analysis**: What's the request asking for?
  - Model: Which model is needed? (Llama 70B vs Mistral 7B)
  - Input size: How many tokens?
  - Output target: How long should response be?
  - QoS requirement: Do we need <100ms latency or is 5 seconds okay?
- **Node Capability Matching**: Which nodes can handle this?
  - Do they have the model?
  - Do they have enough VRAM?
  - Can they meet the QoS requirement (latency)?
- **Cost Calculation**: Local vs cloud trade-off
  - Local: (hardware depreciation + electricity) / request
  - Cloud: per-token pricing * tokens in request
  - Example: Home-server costs $0.0001/1000 tokens vs OpenAI $0.02/1000 tokens
- **Load Awareness**: Don't overload any single node
  - If node A has 5 concurrent requests at capacity, route to node B
  - Track queue times; if too long, burst to cloud
- **Routing Policies**: User chooses priority
  - Minimize cost: Use local whenever possible, cloud as last resort
  - Minimize latency: Use fastest node (often cloud), local as fallback
  - Balanced: Cost-latency trade-off (90% local, 10% cloud for headroom)
  - Prefer local: Always local unless it will fail

**User Coaching Example**:
```
ROUTING EXAMPLES:

Request 1: Summarize a 10-page document with Mistral 7B
Input size: ~2,000 tokens | Output target: ~300 tokens | QoS: <5 seconds okay

Capability analysis:
- home-server (Mistral 7B): ✓ available, <500ms latency
- gaming-pc (Mistral 7B): ✓ available, 5ms latency, not yet online
- OpenAI API: ✓ available, ~200ms latency, costs $0.0004

Routing decision (policy: minimize_cost):
Selected: home-server
Reasoning: Available now, local network, costs $0.00001 vs $0.0004 cloud
Estimated latency: 450ms
Actual cost: $0.00001

---

Request 2: Real-time chat response with Claude 3.5 Sonnet
Input size: ~500 tokens | Output target: ~200 tokens | QoS: <1 second required

Capability analysis:
- Local: No local Claude available
- OpenAI: Has GPT-4, ~200ms latency, $0.01 cost
- Anthropic API: Has Claude, ~150ms latency, $0.005 cost

Routing decision (policy: minimize_latency):
Selected: Anthropic API (Claude)
Reasoning: No local option, Claude is optimal model, latency acceptable
Estimated latency: 150ms (exceeds 1s QoS but best available)
Estimated cost: $0.005

---

Request 3: Background embedding job for 1000 documents with local model
Input: ~10,000 tokens total | QoS: <30 seconds okay

Capability analysis:
- home-server: Overloaded (4/6 concurrent requests), queue time ~10s
- gaming-pc: Available but offline (not scheduled), would need 10 min to boot
- Local embedding model: Always available, <50ms

Routing decision (policy: minimize_cost):
Selected: home-server (wait in queue)
Reasoning: Will free up in ~30s, saves $0.001 vs cloud
Alternative: gaming-pc would save money but requires booting
Fallback: Cloud if home-server queue > 30s

Queue management: 3 requests ahead, estimated wait time 12 seconds
Total time: 12s wait + 25s processing = ~37s (within 30s QoS? Close)
If critical: Burst overflow to cloud

---

Request 4: Power-intensive task (1000 inference requests, Llama 70B)
Model: Llama 70B | Total tokens: ~500,000

Capability analysis:
- home-server (Llama 70B): Only 2 concurrent capacity, would queue 998 requests
- gaming-pc: Can't run 70B (only 12GB VRAM)
- Claude API: Costs ~$10 for this volume

Routing decision (policy: minimize_cost with overflow):
Primary: home-server (2 concurrent)
Secondary: Batch run overnight on home-server (minimize electricity cost)
Alternative: Cloud burst if needed urgently

Recommended approach: Queue for overnight run
- Off-peak cost: Home-server electricity is $0.002 per 500k tokens
- Cloud cost: Would be ~$10
- Savings: $9.998
- Time: 4-6 hours overnight (acceptable for batch job)
```

---

### 3. Model Management Engine
**Purpose**: Track which models are deployed where. Version management, automatic updates, A/B testing between versions.

**Data Model**:
```python
class DeployedModel(Base):
    __tablename__ = "deployed_models"
    id: str = Column(String, primary_key=True)
    model_name: str  # "Mistral 7B", "Llama 2 70B"
    model_version: str  # "v2.0", "instruct-q4"
    node_id: str  # Which node has this model
    deployment_date: datetime
    quantization: str  # "fp16", "int8", "int4"
    disk_space_used_gb: float
    last_updated: datetime
    is_active: bool  # Is this version currently used?

class ModelVersion(Base):
    __tablename__ = "model_versions"
    id: str = Column(String, primary_key=True)
    model_name: str
    version: str
    release_date: datetime
    improvements: list[str]  # What's new
    performance_metrics: dict  # Speed, quality, size
    breaking_changes: bool
    recommended: bool

class ModelUpdate(Base):
    __tablename__ = "model_updates"
    id: str = Column(String, primary_key=True)
    deployed_model_id: str
    old_version: str
    new_version: str
    update_date: datetime
    update_reason: str  # "bug_fix", "performance", "feature", "auto_update"
    automatic: bool

class ABTest(Base):
    __tablename__ = "ab_tests"
    id: str = Column(String, primary_key=True)
    model_a: str  # e.g., "Mistral 7B v1.0"
    model_b: str  # e.g., "Mistral 7B v2.0"
    test_duration: datetime
    metric_tracked: str  # "speed", "quality", "cost"
    results: dict  # Which performed better
    winner: Optional[str]  # Model A or B
```

**Implementation**:
- **Inventory Tracking**: Know exactly what's running where
  - Home-server: Llama 70B (fp16), Mistral 7B (int4), embeddings (onnx)
  - Gaming PC: Llama 13B (int8), Mistral 7B (fp16)
  - MacBook: ORCA Mini (int4), embeddings (Metal)
- **Version Management**: Semantic versioning for models
  - v1.0, v1.1 (bug fixes), v2.0 (major improvements)
  - Track when each version was deployed
  - Know which versions are obsolete vs current
- **Update Strategy**: When to update?
  - Automatic: Security patches, critical bugs
  - Manual: Performance improvements, new features
  - Staged: Update one node first, monitor, then roll out to others
- **A/B Testing**: Compare models directly
  - Run version 1.0 on 50% of requests, v2.0 on 50%
  - Track which produces better results (faster, more accurate, cheaper)
  - Automatically promote winner
- **Rollback Capability**: If new version fails, revert to previous
  - Keep previous version available for 7 days post-update
  - Auto-rollback if error rate exceeds threshold

**User Coaching Example**:
```
MODEL INVENTORY:

Home-Server:
✓ Llama 2 70B (fp16, 23GB) - v2.0 (current, deployed 2 weeks ago)
  - Previous: v1.0 (deprecated, deleted)
  - Performance: 180 tokens/sec, excellent quality
  - A/B test vs v1.0: 15% faster, same quality → v2.0 winner

✓ Mistral 7B (int4, 4.5GB) - v1.0 (deployed 1 month ago)
  - Stable, proven, no updates pending
  - Performance: 420 tokens/sec, very good quality

✓ Embeddings (ONNX, 350MB) - v3.1 (latest, deployed today)
  - Updated for better semantic matching
  - Zero downtime update (new version loaded alongside old)
  - A/B testing against v3.0 (50/50 split this week)

---

Gaming PC:
✓ Llama 2 13B (int8, 11GB) - v2.0 (synced from home-server)
  - Auto-updated when home-server tested v2.0
  - No local testing needed, trust home-server's A/B test results
  - Performance: 200 tokens/sec on RTX 4070

✓ Mistral 7B (fp16, 7.2GB) - v1.0
  - Same version as home-server, stable
  - No updates needed

---

MacBook Pro:
✓ ORCA Mini (int4, 2.5GB) - v1.0
  - Good for edge tasks on lower power
  - No newer version available

✓ Embeddings (Metal backend, 150MB) - v3.1
  - Auto-synced with home-server

---

PENDING UPDATES:

Llama 2 70B v2.1 available (released yesterday)
- Improvement: 12% faster inference
- Risk level: Low (minor version)
- Recommended: Auto-update home-server this weekend (off-peak)
- Impact: Zero downtime deployment

Mistral 7B v1.1 available (released last week)
- Improvement: Bug fix for edge case in instruction following
- Risk level: Very low (patch)
- Recommended: Auto-update all nodes immediately
- Impact: Fixes issue affecting ~2% of requests

---

UPDATE POLICY:
- Security/critical bugs: Auto-update within 24 hours
- Performance improvements: Auto-update on next scheduled maintenance
- Minor features: User chooses (automatic or manual)
- Major versions: Requires A/B testing + manual approval

ROLLBACK CAPABILITY:
All nodes keep previous version for 7 days post-update.
If v2.1 has issues, auto-rollback to v2.0 takes 30 seconds.
```

---

### 4. Cost Comparison Engine
**Purpose**: Real-time cost tracking—local vs cloud. When is local cheaper? When burst to cloud?

**Data Model**:
```python
class CostProfile(Base):
    __tablename__ = "cost_profiles"
    id: str = Column(String, primary_key=True)
    item_type: str  # "hardware", "electricity", "api_call"
    description: str
    cost_usd: float
    time_period: str  # "one_time", "monthly", "per_token", "per_inference"
    notes: str

class HardwareCost(Base):
    __tablename__ = "hardware_cost"
    id: str = Column(String, primary_key=True)
    hardware_item: str  # "RTX 3090", "home-server CPU"
    purchase_price: float
    purchase_date: datetime
    expected_lifetime_years: float
    annual_depreciation: float
    current_residual_value: float

class ElectrityCost(Base):
    __tablename__ = "electricity_cost"
    id: str = Column(String, primary_key=True)
    node_id: str
    power_draw_watts: float
    estimated_monthly_kwh: float
    local_electricity_rate_per_kwh: float
    estimated_monthly_cost: float
    annual_cost: float

class APICallCost(Base):
    __tablename__ = "api_call_cost"
    id: str = Column(String, primary_key=True)
    provider: str  # "OpenAI", "Anthropic", "other"
    model: str
    cost_per_1k_tokens_input: float
    cost_per_1k_tokens_output: float
    monthly_estimated_cost: float

class CostComparison(Base):
    __tablename__ = "cost_comparison"
    id: str = Column(String, primary_key=True)
    timestamp: datetime
    task_description: str  # e.g., "Summarize 10-page document"
    local_inference_cost: float
    cloud_inference_cost: float
    cost_savings_percent: float
    breakeven_analysis: dict  # When do hardware investments pay off?
```

**Implementation**:
- **Local Cost Calculation**
  - Hardware depreciation: Purchase price / expected years of use
  - Electricity: Power draw (W) * Hours used * Local electricity rate
  - Storage: Nominal cost (already sunk, ~$1/month for 1TB storage)
  - Software: Free (open-source models)
  - Example: 500k token inference on home-server = $0.002 (hardware + electricity)
- **Cloud Cost Calculation**
  - Per-token pricing from API provider
  - Track actual token usage per request
  - Example: 500k tokens on OpenAI = $10 (at $0.02/1k tokens)
- **Break-Even Analysis**: When does hardware investment pay off?
  - Home-server hardware cost: $2,000
  - Monthly local cost: $15 (electricity + depreciation)
  - Monthly cloud cost (equiv. usage): $500
  - Savings/month: $485
  - Payoff period: 4 months
- **Real-Time Routing Decision**: Use cost data to route
  - Local available and <100ms away: Use local (save $0.01-1.00)
  - Local overloaded but queue <5min: Use local (save money, wait acceptable)
  - Cloud available and <500ms: Consider cost vs latency trade-off
- **Budgeting**: Track total inference costs
  - Local: $X/month actual costs
  - Cloud: $Y/month if used instead
  - Savings achieved: $Y - $X

**User Coaching Example**:
```
COST COMPARISON ANALYSIS:

Today's inference activity:
- 125 local inferences (home-server): Cost = $0.03
- 8 cloud inferences (OpenAI): Cost = $0.08
- Total: $0.11

If all were cloud: $0.95 (savings: $0.84 today)

---

WEEKLY BREAKDOWN:

Local inference (home-server + gaming PC):
- Average 700 inferences/week
- Equivalent cloud cost: $6.50
- Actual local cost: $0.25
- Savings: $6.25/week

Cloud bursts (overflow + no local option):
- 40 inferences/week
- Cost: $0.40/week

Total weekly cost: $0.65
Total if all cloud: $6.90
Weekly savings: $6.25

---

MONTHLY PROJECTION:

Local inference: ~2,800 inferences
- Local cost: $1.00
- Cloud equivalent: $26
- Savings: $25

Cloud bursts: ~160 inferences
- Cost: $1.60

Total monthly cost: $2.60
Equivalent cloud cost: $27.60
Monthly savings: $25.00

---

HARDWARE AMORTIZATION:

Home-server investment: $2,000
- GPU (RTX 3090): $1,200
- Server hardware: $800

Depreciation schedule:
- Expected life: 5 years
- Annual depreciation: $400
- Monthly depreciation: $33.33

Monthly electricity:
- Power draw: 250W average
- Usage: ~8 hours/day = 60 kWh/month
- Rate: $0.12/kWh
- Cost: $7.20/month

Total monthly hardware cost: $40.53

---

PAYOFF ANALYSIS:

Monthly local inference cost: $1.00 (tokens + electricity wear)
Monthly hardware depreciation: $33.33
Total monthly cost (amortized): $34.33

Equivalent cloud cost: $27.60
Apparent loss: $6.73/month

REALITY CHECK:
You've been running this setup for 14 months. Hardware has already paid for
itself in electricity savings and inference cost reduction. The remaining
depreciation is being paid down monthly.

Break-even was reached at month 4.
Month 15 onward is pure profit (or lower cost than cloud alternative).

MULTI-YEAR VIEW:
Year 1 cost: $2,000 (initial investment)
Year 2 cost: $412 (annual depreciation + electricity)
Year 3 cost: $412
Year 4 cost: $412
Year 5 cost: $412

5-year total: $3,648
Equivalent 5-year cloud cost: $138/month * 60 = $8,280
5-year savings: $4,632

ROI: 127% (hardware investment paid for itself 1.3x over)

---

DECISION RULES EMBEDDED IN ROUTING:

Rule 1: If local available and latency <500ms → use local (saves money)
Rule 2: If local overloaded but queue <5min → use local (accept wait)
Rule 3: If local unavailable (offline) → use cloud (no choice)
Rule 4: If latency <100ms required → burst to cloud only if local can't meet
Rule 5: If cost is primary concern → always prefer local unless it fails
```

---

### 5. Performance Monitoring Engine
**Purpose**: Throughput, latency, quality metrics per node and per model. Identify bottlenecks, predict capacity needs.

**Data Model**:
```python
class PerformanceMetric(Base):
    __tablename__ = "performance_metrics"
    id: str = Column(String, primary_key=True)
    node_id: str
    model_name: str
    metric_type: str  # "throughput", "latency", "accuracy", "resource"
    value: float
    timestamp: datetime
    sample_size: int  # How many inferences contributed to this metric

class LatencyProfile(Base):
    __tablename__ = "latency_profile"
    id: str = Column(String, primary_key=True)
    node_id: str
    model_name: str
    latency_p50_ms: float  # Median latency
    latency_p95_ms: float  # 95th percentile (worst 5%)
    latency_p99_ms: float  # 99th percentile (worst 1%)
    latency_max_ms: float  # Absolute maximum observed
    update_time: datetime

class ThroughputProfile(Base):
    __tablename__ = "throughput_profile"
    id: str = Column(String, primary_key=True)
    node_id: str
    model_name: str
    tokens_per_second: float
    concurrent_requests_supported: int
    queue_depth_at_saturation: int
    update_time: datetime

class CapacityPrediction(Base):
    __tablename__ = "capacity_prediction"
    id: str = Column(String, primary_key=True)
    node_id: str
    current_capacity_percent: float
    projected_capacity_7days: float
    projected_capacity_30days: float
    recommendation: str  # "monitor", "upgrade_soon", "upgrade_now"
```

**Implementation**:
- **Real-Time Latency Tracking**
  - Measure time from request submission to first token returned
  - Track p50, p95, p99 (percentiles matter: p99 is the worst experience)
  - Update latency profile every 100 requests
- **Throughput Measurement**
  - Tokens per second sustained
  - Max concurrent requests before degradation
  - Queue depth when saturated
- **Quality Monitoring**
  - Track inference quality (if comparing models)
  - Consistency of outputs
  - Error rate per node
- **Resource Monitoring**
  - GPU utilization percentage
  - Memory usage
  - Thermal throttling (temperature monitoring)
  - Power draw under load
- **Bottleneck Identification**
  - Is GPU the limit? (GPU 100%, CPU <50%)
  - Is CPU the limit? (CPU maxed)
  - Is memory the limit? (Swapping to disk)
  - Is network the limit? (latency spikes with network load)
- **Capacity Prediction**
  - Current traffic trend: increasing, stable, decreasing?
  - If trend continues, when will node saturate?
  - Recommend hardware upgrade or workload shift

**User Coaching Example**:
```
PERFORMANCE MONITORING DASHBOARD:

Home-Server (RTX 3090):

Llama 70B (fp16):
- Throughput: 180 tokens/sec sustained
- Latency p50: 285ms (first token)
- Latency p95: 340ms
- Latency p99: 420ms
- Concurrent capacity: 2 requests
- Current utilization: 45% (1.5 concurrent avg)
- GPU load: 92% | Temp: 71°C | Memory: 22.5GB/24GB
- Trend: Stable (no growth in demand over past 7 days)

Mistral 7B (int4):
- Throughput: 420 tokens/sec sustained
- Latency p50: 125ms
- Latency p95: 180ms
- Latency p99: 210ms
- Concurrent capacity: 6 requests
- Current utilization: 15% (avg 0.9 concurrent)
- GPU load: 35% | Temp: 48°C | Memory: 5.2GB/24GB
- Trend: Growing slightly (5% increase in requests week-over-week)

---

Gaming PC (RTX 4070):

Llama 13B (int8):
- Throughput: 200 tokens/sec sustained
- Latency p50: 220ms
- Latency p95: 280ms
- Latency p99: 350ms
- Concurrent capacity: 4 requests
- Current utilization: 10% (offline hours, only evening usage)
- GPU load: N/A (offline) | Scheduled: 8pm-11pm daily
- Trend: Stable (evening-only usage)

Mistral 7B (fp16):
- Throughput: 360 tokens/sec sustained
- Latency p50: 150ms
- Latency p95: 200ms
- Latency p99: 260ms
- Concurrent capacity: 4 requests
- Current utilization: 8%
- Trend: Minimal usage (prefers home-server)

---

BOTTLENECK ANALYSIS:

Home-Server:
✓ GPU is primary limit for Llama 70B (92% utilization peak)
✓ Memory is adequate (22.5GB / 24GB at peak)
✓ CPU is not bottleneck (uses <30% cores)
✓ Network is not bottleneck (local 2ms latency)

Conclusion: Performance is GPU-limited, which is expected.
No upgrades needed; performance is optimal for hardware.

---

CAPACITY PREDICTION (7-day, 30-day):

Mistral 7B (growing 5%/week):
- Current: 15% utilization
- 7-day projection: 16% (stable)
- 30-day projection: 19% (still plenty of headroom)
- Recommendation: MONITOR (no action needed)

Llama 70B (stable):
- Current: 45% utilization
- 7-day projection: 45% (no growth)
- 30-day projection: 45% (stable demand)
- Recommendation: MONITOR (stable, no growth anticipated)

Gaming PC (offline most of day):
- Evening peak: 25% utilization when online
- 30-day projection: Same (scheduled usage)
- Recommendation: MONITOR (sufficient capacity)

---

HEALTH CHECK:

✓ All nodes performing normally
✓ Latencies are acceptable (p99 <500ms)
✓ No thermal issues
✓ No thermal throttling
✓ GPU memory is ample
✓ Network latency is minimal

Status: HEALTHY

Next upgrade recommendation:
- None needed in next 6 months
- If Mistral traffic continues growing 5%/week, consider optimization
  (quantization to int4, or distribute to gaming PC)
- Next major upgrade: 2027 (new GPU generation)
```

---

### 6. Scaling Intelligence Engine
**Purpose**: Recommend hardware upgrades, model optimizations, or cloud burst strategies based on usage patterns.

**Data Model**:
```python
class ScalingRecommendation(Base):
    __tablename__ = "scaling_recommendations"
    id: str = Column(String, primary_key=True)
    timestamp: datetime
    trigger: str  # "capacity_exceeded", "latency_degradation", "cost_optimization"
    current_capacity_percent: float
    recommended_action: str  # "upgrade_gpu", "quantize_model", "cloud_burst", "none"
    hardware_options: list[dict]  # [{gpu_model, cost, expected_improvement}]
    roi_calculation: dict  # How long to pay off upgrade?

class OptimizationStrategy(Base):
    __tablename__ = "optimization_strategies"
    id: str = Column(String, primary_key=True)
    strategy_name: str  # "Quantize to int4", "Distribute across nodes"
    target_metric: str  # "reduce_memory", "increase_throughput", "reduce_power"
    estimated_improvement: float
    implementation_effort: str  # "trivial", "easy", "moderate", "hard"
    cost: float

class CloudBurstStrategy(Base):
    __tablename__ = "cloud_burst_strategy"
    id: str = Column(String, primary_key=True)
    trigger_condition: str  # "local_queue_exceeds_5min", "latency_exceeds_slo"
    burst_target: str  # "OpenAI", "Anthropic", "generic"
    estimated_burst_frequency: str  # "never", "rare", "weekly", "daily"
    estimated_burst_cost: float  # Monthly cost if burst happens
```

**Implementation**:
- **Hardware Upgrade Analysis**
  - Is GPU at 100% utilization? → Upgrade GPU
  - Is CPU bottlenecking? → Upgrade CPU
  - Is memory tight? → Add RAM or quantize models
  - ROI: How quickly does upgrade pay for itself?
- **Model Optimization**
  - Can we quantize to int4? (Save 75% memory, lose 2% accuracy)
  - Can we use a smaller model? (Mistral 7B instead of 70B)
  - Can we distribute workload across nodes?
- **Cloud Burst Strategy**
  - When does local capacity get overwhelmed?
  - How often should we burst to cloud?
  - What's the cost trade-off?
- **Distributed Inference**
  - Split a large batch across multiple nodes
  - Example: 10 concurrent requests, 2 local capacity → send 6 to local, 4 to cloud
  - Example: Distribute Llama inference across home-server (GPU) + gaming PC (GPU)
- **Workload Characterization**
  - Peak hours: When do you use inference most?
  - Batch vs real-time: Which workloads are batch (can wait)?
  - SLO requirements: How fast does each type need to be?

**User Coaching Example**:
```
SCALING RECOMMENDATIONS:

Current State:
- Llama 70B requests: Growing 3%/week
- Mistral requests: Growing 5%/week
- Utilization: 45% today, projected 55% in 30 days

Trigger: Capacity trending toward saturation in 90 days

OPTION 1: Upgrade GPU (RTX 4090, $2,000)
- Current: RTX 3090 (24GB VRAM, 180 tokens/sec)
- Upgrade: RTX 4090 (24GB VRAM, 280 tokens/sec)
- Improvement: 56% throughput increase
- Cost: $2,000
- ROI: Saves ~$1,200/year in avoided cloud burst costs
- Payoff period: 20 months
- Recommendation: DEFER (not urgent, can optimize first)

OPTION 2: Quantize models to int4
- Llama 70B (fp16): 23GB → 8GB
- Mistral 7B (int4): Already optimized
- Allows running 2 concurrent Llama (currently 1) without GPU memory issues
- Cost: Free (software change)
- Improvement: +100% concurrent capacity (1 → 2)
- Impact on quality: <1% accuracy loss (acceptable)
- Effort: 30 minutes
- Recommendation: DO THIS FIRST

OPTION 3: Add gaming PC to Llama pool
- Gaming PC (RTX 4070) can run Llama 13B
- Not quite 70B, but close enough for many tasks
- Distribute overflow to gaming PC
- Cost: Already purchased, just distribute workload
- Improvement: +1 concurrent Llama capacity
- Effort: 1 hour (load balancer config)
- Recommendation: DO THIS (easy win)

OPTION 4: Cloud burst strategy
- Trigger: When local queue exceeds 5 minutes
- Burst provider: OpenAI (has best latency for this region)
- Estimated burst frequency: 2-3x/month
- Estimated burst cost: $50/month
- Improvement: No local upgrade needed
- Recommendation: CONSIDER AS COMPLEMENT

---

RECOMMENDED SCALING PLAN (Next 90 Days):

Phase 1 (Week 1): Quantize Llama 70B to int4
- Free, 30 minutes work
- Expected result: Llama 70B concurrent capacity 1 → 2
- New utilization: 45% → 40% (more headroom)

Phase 2 (Week 2): Configure gaming PC for Llama 13B distribution
- Free, 1 hour work
- Expected result: Additional Llama capacity during evening hours
- New utilization: 40% → 35%

Phase 3 (Month 2): Enable cloud burst for overflow
- Minimal config, $50/month cost
- Expected result: Handle spike traffic without queue
- Fallback if local saturates

Phase 4 (Month 4): Evaluate if GPU upgrade is still needed
- By then, you'll know actual growth rate
- If growth continues, RTX 4090 upgrade makes sense
- If growth slows, no upgrade needed

---

PROJECTED OUTCOME:
After phases 1-3, you have:
- Llama 70B: 2 concurrent (was 1) = +100% capacity
- Llama 13B: 2 concurrent (distributed across nodes)
- Mistral: 6 concurrent (unchanged)
- Cloud burst: On-demand for spikes
- Total capacity: ~4x more than today
- Cost: $0 + $50/month burst backup
- Quality: Negligible impact (int4 quantization)

Timeline: Implemented in 4 weeks
Cost to implement: $50/month (only if burst happens)
Payoff vs. GPU upgrade: $2,000 savings

---

NEXT STEPS:
1. Quantize Llama 70B to int4 this week
2. Monitor quality (should be imperceptible)
3. Configure gaming PC distribution week 2
4. Set cloud burst guardrail at 5-minute queue threshold
5. Re-evaluate in 30 days as traffic grows
```

---

## MVP Feature Set (Phased)

### Phase 1: Node Discovery (Weeks 1-2)
- Manual node registration
- Heartbeat monitoring
- Basic hardware inventory

### Phase 2: Routing (Weeks 3-4)
- Smart routing based on capability matching
- Cost calculation (local vs cloud)
- Basic load balancing

### Phase 3: Models + Monitoring (Weeks 5-6)
- Model version tracking
- Basic performance monitoring (latency, throughput)
- A/B testing framework

### Phase 4: Intelligence (Weeks 7-8)
- Cost comparison engine
- Capacity prediction
- Scaling recommendations

---

## Success Metrics

1. **Cost Reduction**: 70%+ savings vs cloud APIs (with amortized hardware)
2. **Latency**: p99 latency <500ms for local inferences
3. **Uptime**: 99%+ availability (local nodes + cloud fallback)
4. **Routing Accuracy**: 90%+ of routes are optimal (fast + cheap)
5. **Node Utilization**: 50-70% average utilization (headroom for peaks)
6. **Decision Quality**: 85%+ of scaling recommendations are followed
7. **System Health**: Zero out-of-memory crashes, thermal protection engaged

---

## Technical Dependencies

- FastAPI (node coordination, routing API)
- PostgreSQL (metrics, decisions, history)
- Redis (real-time node state, queue)
- Distributed inference frameworks (vLLM, TGI, Ollama)
- NVIDIA CUDA/ROCm (GPU acceleration)
- Monitoring (Prometheus, Grafana)

---

## Notes for Implementation

1. **Start with manual nodes** — Auto-discovery is nice-to-have, manual registration is sufficient
2. **Build cost tracking first** — Understanding economics drives all routing decisions
3. **Monitor everything** — You can't optimize what you don't measure
4. **Test routing extensively** — Wrong routing decisions are expensive
5. **Cloud fallback is critical** — Local might fail; always have cloud backup
6. **Update process is sensitive** — Model versions matter; A/B test before full rollout
7. **Thermal management is important** — Sustained 100% GPU load creates heat; monitor temps
