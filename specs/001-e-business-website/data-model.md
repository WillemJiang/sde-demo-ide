# Data Model

**Feature**: E-Business Website

This document outlines the data models for the key entities in the e-business website, based on the feature specification.

## User
Represents a customer account.

- **id**: `integer`, primary key
- **name**: `string`, not nullable
- **email**: `string`, unique, not nullable
- **password**: `string` (hashed), not nullable
- **shipping_address**: `string`, nullable

## Product
Represents an item available for sale.

- **id**: `integer`, primary key
- **name**: `string`, not nullable
- **description**: `text`, not nullable
- **price**: `decimal`, not nullable
- **image_url**: `string`, nullable

## Order
Represents a customer's purchase.

- **id**: `integer`, primary key
- **user_id**: `integer`, foreign key to `User`
- **total_amount**: `decimal`, not nullable
- **status**: `string` (e.g., "pending", "paid", "shipped"), not nullable
- **created_at**: `datetime`, default now

## OrderItem
Represents a line item within an order.

- **id**: `integer`, primary key
- **order_id**: `integer`, foreign key to `Order`
- **product_id**: `integer`, foreign key to `Product`
- **quantity**: `integer`, not nullable
- **price**: `decimal`, not nullable