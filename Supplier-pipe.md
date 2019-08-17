# Supplier pipe

A routing pipe to fill inventories.

When connected to an inventory and properly configured, this pipe will request the configured items on the network, and wait until the item arrives to re-request. When the inventory is full, it will stop requesting.