# UrbanFlow

UrbanFlow is a Smart City Resource Management System built on the Stacks blockchain. It provides a decentralized framework for managing urban resources such as parking, waste disposal, and energy distribution. By integrating IoT devices and enabling transparent payments in STX, UrbanFlow ensures efficient and accountable city operations.

---

## Key Features

### 1. Resource Registration

* Admins can register new city resources (parking spots, waste bins, energy units).
* Each resource includes details such as type, location, capacity, and price.

### 2. Parking Management

* Citizens can reserve parking spots by paying the required fee in STX.
* Smart contract tracks vehicle ID, reservation duration, and spot availability.
* Automated updates ensure accurate availability of spaces.

### 3. Waste Management

* IoT-enabled waste bins report fill levels in real time.
* The system tracks collection history and flags bins needing service.
* Helps optimize waste collection routes and reduce inefficiencies.

### 4. Energy Allocation

* Users can allocate and pay for energy units in STX.
* Tracks allocated, used, and remaining energy per user.
* Pricing is based on a configurable per-unit energy rate.

### 5. IoT Device Integration

* IoT devices can be registered and linked to specific resources.
* Devices provide updates such as waste levels or energy usage.
* The contract maintains device status, type, and last activity.

---

## Contract Components

* **Constants**: Predefined error codes, resource types, and pricing rules.
* **Data Variables**: Admin address, resource counter, base fees, and energy rates.
* **Maps**: Store details for resources, parking spots, waste bins, energy usage, and IoT devices.
* **Functions**:

  * **Public**: Register resources, reserve parking, update waste bins, allocate energy, register IoT devices.
  * **Read-only**: Query resource details, parking status, waste bin status, energy usage, and device status.
  * **Private**: Admin authorization checks.

---

## Example Use Cases

* **Parking**: A driver reserves a spot for two hours, pays the required STX, and the contract locks the spot until expiry.
* **Waste Collection**: A smart bin detects 90% fill level and flags itself for servicing, alerting collection teams.
* **Energy**: A household pre-purchases 50 kWh, pays via the contract, and consumption is tracked against the allocation.

---

## Security and Governance

* Only the admin can register resources and IoT devices.
* Payments are handled directly through the blockchain for transparency.
* Error handling ensures invalid operations such as overbooking or unauthorized access are rejected.

---

## Read-Only Queries

* `get-resource-details` – Fetch metadata of a resource.
* `get-parking-status` – Check if a parking spot is occupied.
* `get-waste-bin-status` – Retrieve the fill level and service status of a bin.
* `get-energy-usage` – View energy allocation and consumption for a user.
* `get-device-status` – Get the current status of an IoT device.

---

## Conclusion

UrbanFlow provides a scalable, transparent, and IoT-integrated system for managing smart city resources. By leveraging blockchain’s trustless environment, it ensures that city operations such as parking, waste, and energy are managed efficiently while maintaining accountability.