cluster_config = {
    "cluster_name": "dhaka-prod-east",
    "total_max_slots": 8,
    "active_nodes": [
        "10.0.1.15",
        "10.0.1.16",
        "10.0.1.17",
        "10.0.1.18",
        "10.0.1.19"
    ]
}

def calculate_capacity(config):

    # Active Nodes Count
    active_count = 0

    for node in config["active_nodes"]:
        active_count += 1

    # Utilization Percentage
    utilization = (active_count / config["total_max_slots"]) * 100

    # Summary Report
    print(f"Cluster Name: {config['cluster_name']}")
    print(f"Total Max Slots: {config['total_max_slots']}")
    print(f"Active Nodes: {active_count}")
    print(f"Cluster Utilization: {utilization:.2f}%")

# Execute the audit tool
calculate_capacity(cluster_config)