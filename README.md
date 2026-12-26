# KARIGOR

### Artisans & Makers Marketplace

Handmade by Bangladeshi artisans, ordered online.

KARIGOR is an online marketplace where Bangladeshi artisans (woodworkers, potters, weavers, nakshi kantha and jute makers) sell handmade goods and take custom orders from buyers.

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Target Audience](#2-target-audience)
3. [Tech Stack](#3-tech-stack)
4. [Key Features](#4-key-features)
5. [Authentication](#5-authentication)
6. [CRUD Operations](#6-crud-operations)
7. [API Endpoints](#7-api-endpoints)
8. [UI Design](#8-ui-design)
9. [Project Milestones](#9-project-milestones)
10. [Team Members](#10-team-members)

## 1. Project Overview

Many artisans sell only through Facebook pages and word of mouth, with no order tracking, payment safety or reviews. Buyers have no reliable way to compare quotes for custom work or protect their money. KARIGOR addresses this with three roles:

- **Buyer:** browses, orders, pays, reviews and messages sellers.
- **Seller (Artisan):** manages a store, stock, products, orders and messages.
- **Admin:** verifies sellers and manages users, orders, payments and disputes.

Revenue comes from commission, premium listings and verified-seller subscriptions.

## 2. Target Audience

- Buyers looking for authentic handmade or custom-made products.
- Small artisans who need an affordable online storefront without technical skills.

## 3. Tech Stack

| Component | Technology |
|---|---|
| Frontend | React (Vite), Tailwind CSS |
| Backend | Laravel (PHP) |
| Database | PostgreSQL |
| Cache & Queues | Redis, Laravel Horizon |
| API | REST API |
| Rendering | Client-Side Rendering (CSR) |
| Real-time Chat | Node.js + Socket.IO |
| AI | Groq API (Gemini free tier as fallback) |
| Payment | SSLCommerz, bKash, Nagad |
| Image Storage | Cloudinary or S3-compatible bucket |

## 4. Key Features

### Buyer
- Search, filter and browse by category, price, district, craft type and rating.
- Cart and checkout, split into one order per artisan.
- Custom requests with budget, deadline and reference images, then quote comparison.
- Order tracking, messaging, reviews and disputes.
- Payment held until delivery is confirmed.

### Seller
- Shop profile, product and stock management.
- Quote submission, order handling and courier tracking.
- Sales dashboard, earnings and payout history.
- Verified subscriptions and featured listings.

### Admin
- Artisan verification.
- User, category and tag management.
- Order and payment monitoring, release or refund of held payments.
- Subscription plans and dispute resolution.

### AI Features
- **Listing Assistant:** turns keywords into a draft title, description and tags.
- **Image Description Helper:** suggests a description from a product photo.
- **Smart Search:** turns a sentence such as "wooden tray for a gift under 3000 tk" into filters.
- **Recommendations:** similar items, For You picks and trending products.
- **Stock Alerts:** notifies sellers about low or empty stock.

## 5. Authentication

- Users register and log in with email or phone.
- Access is role-based: Buyer, Seller and Admin.
- Artisans are verified by an admin.
- Admin access is separate and protected.

## 6. CRUD Operations

| Operation | Description |
|---|---|
| Create | Create accounts, addresses, products, custom requests, quotes, orders and reviews. |
| Read | View products, shops, orders, messages, notifications and dashboards. |
| Update | Update profiles, addresses, products, stock and order status. |
| Delete | Remove saved addresses, products, categories and tags. |

## 7. API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/register` | Create an account |
| POST | `/api/login` | Log in |
| POST | `/api/logout` | Log out |
| GET | `/api/me` | Retrieve the current user |
| PATCH | `/api/me` | Update the current user |
| GET | `/api/addresses` | List saved addresses |
| POST | `/api/addresses` | Add an address |
| PATCH | `/api/addresses/{id}` | Update an address |
| DELETE | `/api/addresses/{id}` | Delete an address |
| GET | `/api/notifications` | List notifications |
| PATCH | `/api/notifications/read-all` | Mark all notifications as read |

## 8. UI Design

The user interface is designed to provide a clean and easy marketplace experience for buyers, sellers and admins.

[View KARIGOR UI Design](https://canva.link/nsj4nzc4fq0vatn)

## 9. Project Milestones

| Milestone | Planned Work |
|---|---|
| **Milestone 1: Foundation** | Set up the project, database, Laravel backend, React frontend, authentication and roles. |
| **Milestone 2: Core Marketplace** | Implement shops, products, search, cart, orders, custom requests and admin verification. |
| **Milestone 3: Trust, AI & Completion** | Implement payments, chat, reviews, disputes, AI features and final testing. |

## 10. Team Members

| Roll No. | Name | Role |
|---|---|---|
| 00724105101064 | Farhana Rahman | Team Leader |
| 00724105101075 | Anjadul Islam Adnan | Frontend Developer |
| 00724105101163 | Sourov Das | Backend Developer |
