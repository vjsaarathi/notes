---
tags:
  - design-pattern
  - java
  - architecture
  - gateway
---
# Gateway

## The idea

A Gateway gives application code a focused interface for communicating with an external system. It hides protocol, authentication, request mapping, and error translation behind a boundary.

## Java example

~~~~java
record Shipment(String trackingId) {}
interface ShippingGateway {
  Shipment createShipment(String address);
}
interface VendorShippingApi {
  String bookDelivery(String postalAddress);
}
final class VendorGateway implements ShippingGateway {
  private final VendorShippingApi vendor;
  VendorGateway(VendorShippingApi vendor) { this.vendor = vendor; }

  public Shipment createShipment(String address) {
    String id = vendor.bookDelivery(address);
    if (id == null || id.isBlank()) {
      throw new IllegalStateException("Vendor did not return a tracking ID");
    }
    return new Shipment(id);
  }
}
~~~~

The rest of the application speaks the ShippingGateway language. Only VendorGateway knows the vendor's API shape.

## When it helps

Use a Gateway around payment processors, shipping providers, cloud APIs, or legacy protocols.

## Benefits and trade-offs

- Vendor-specific details stay at the boundary.
- Replacing or faking the external system is easier.
- Remote calls can still be slow or fail; expose timeout and error behavior clearly.
- Avoid turning one gateway into a generic hub for unrelated integrations.
- Do not leak vendor-specific response objects into the domain.

**Repository source:** [gateway](https://github.com/iluwatar/java-design-patterns/tree/master/gateway).
