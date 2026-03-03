Spark Parallelism on Amazon EC2 – Revision Notes

1. Core Concept: Real Parallelism

Parallelism means multiple CPU cores or machines performing computations at the same time.

In Apache Spark, performance improvements come from:
	•	Multiple CPU cores per machine
	•	Multiple worker nodes
	•	Distributed task execution

This is true parallel computation — not async task switching.

⸻

2. Running Spark on Amazon EC2

Amazon EC2 provides virtual machines (instances) with:
	•	CPU cores
	•	RAM
	•	Network interface
	•	Storage

When running Spark on EC2, you build a distributed cluster using multiple instances.

⸻

3. Spark Cluster Architecture

Driver Node
	•	Coordinates the job
	•	Builds execution plan (DAG)
	•	Schedules tasks

Worker Nodes
	•	Execute tasks
	•	Run executors
	•	Perform actual computations

Each EC2 instance acts as a separate machine in the cluster.

⸻

4. Data Partitioning

Spark splits datasets into partitions.

Example:
	•	100GB dataset
	•	Split into 400 partitions

Each partition can be processed independently.

This enables distributed parallel execution across cores and nodes.

⸻

5. Executors and CPU Usage

On each worker node, Spark launches executors.

Executors:
	•	Are JVM processes
	•	Use allocated CPU cores
	•	Run multiple tasks in parallel

Example:
	•	5 EC2 worker nodes
	•	8 cores each
	•	Total = 40 cores

Spark can run 40 tasks simultaneously.

That is real parallelism.

6. Task Scheduling and DAG Execution

When executing:

df.groupBy("category").count()

Spark:
	1.	Builds a DAG (Directed Acyclic Graph)
	2.	Divides job into stages
	3.	Divides stages into tasks
	4.	Distributes tasks across executors

Typical stages:
	•	Map phase (parallel)
	•	Shuffle phase (data transfer)
	•	Reduce phase (parallel)

  7. Shuffle Phase (Mixed Bound)

During shuffle:
	•	Data moves between nodes over network
	•	Both CPU and network I/O are involved

This phase may become:
	•	CPU bound
	•	Network bound

Efficient distributed systems must handle both.

⸻

8. Horizontal Scaling with EC2

Need more computational power?

Launch more EC2 instances.

More instances → More executors → More cores → More parallel tasks

This is horizontal scaling.

⸻

9. Async vs Parallelism (Big Data Context)

Web APIs:
	•	Usually I/O bound
	•	Async improves latency

Spark:
	•	Often CPU bound
	•	Parallelism improves throughput

Async improves responsiveness.
Parallelism improves large-scale data processing speed.

⸻

10. Engineering Principle

Always identify the bottleneck:
	•	CPU?
	•	Disk?
	•	Network?
	•	Memory?
	•	Shuffle overhead?

Architecture must match what the system is bound by.

⸻

Summary

Spark achieves parallelism on EC2 by:
	•	Splitting data into partitions
	•	Running executors on multiple worker nodes
	•	Using multiple CPU cores per machine
	•	Distributing tasks across the cluster
	•	Scaling horizontally by adding more EC2 instances

Spark is designed for throughput-heavy distributed computation, not simple async request handling.

