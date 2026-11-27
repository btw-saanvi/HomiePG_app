# HomiePG 🏡
### Find your place. Manage your space.

HomiePG is a PG discovery and property management platform designed to make finding and managing paying guest accommodation simpler.

For people looking for a place to stay, HomiePG helps discover PGs based on location, budget, facilities and room preferences.

For property owners and wardens, it provides a central place to publish properties, manage enquiries, handle bookings and take care of everyday operations.

**One platform. Three experiences. A better way to manage PG living.**

---

## ✨ The Idea

Finding a PG shouldn't mean endlessly scrolling through random listings, calling multiple property owners or relying on outdated availability information.

And managing a PG shouldn't mean maintaining rent records in notebooks, calculating electricity bills manually or struggling to keep track of vacant beds.

HomiePG aims to bring both sides together.

- **For PG seekers:** Discover, compare, enquire and book accommodation.
- **For property owners:** List properties, manage occupancy, track finances and oversee operations.
- **For wardens and managers:** Handle enquiries, coordinate visits, manage residents and take care of daily tasks.

## 👥 Who Is HomiePG For?

### 🧑‍🎓 Tenants and PG Seekers
- Search PGs by location and budget.
- Filter by boys, girls or co-ed accommodation.
- Explore room types, facilities, food options and pricing.
- Save favourite properties.
- Contact wardens and submit enquiries.
- Request bookings and track their status.
- Manage rent, electricity bills and complaints after moving in.

### 🏢 Property Owners
- Register and manage multiple PG properties.
- Create and publish property listings.
- Add room details, pricing, facilities and photographs.
- Monitor vacant and occupied beds.
- Assign wardens and property managers.
- Track enquiries and bookings.
- Manage rent, deposits, expenses and property performance.

### 🧑‍💼 Wardens and Managers
- Manage assigned properties.
- Respond to prospective tenants.
- Handle enquiries and schedule property visits.
- Approve or reject booking requests according to permissions.
- Register new residents and allocate beds.
- Record electricity meter readings.
- Manage complaints and daily operations.

## 🔄 How It Works

```text
PROPERTY OWNER
      |
      v
Registers a PG
      |
      v
Adds rooms, pricing, facilities and photos
      |
      v
Publishes property listing
      |
      v
PG SEEKER DISCOVERS THE PROPERTY
      |
      v
Searches, filters and compares PGs
      |
      v
Sends an enquiry
      |
      v
WARDEN RECEIVES THE ENQUIRY
      |
      v
Contacts seeker / schedules a visit
      |
      v
Booking request
      |
      v
Approval and payment
      |
      v
TENANT MOVES IN
      |
      v
Rent, electricity, complaints and daily management
```

## 🛠️ Technology Stack

The planned technology stack:

| Layer | Technology |
|---|---|
| Mobile application | Flutter |
| Programming language | Dart |
| Backend and database | Supabase |
| Database | PostgreSQL |
| Authentication | Supabase Auth |
| File and image storage | Supabase Storage |
| Live updates | Supabase Realtime |
| Version control | Git and GitHub |

The architecture is intended to support multiple independent property owners, each managing their own properties and assigned staff.

## 🧩 Core Modules

- PG discovery and search
- Property listings and details
- Location and budget filters
- Owner onboarding and property registration
- Enquiry and communication management
- Booking and room allocation
- Tenant and resident management
- Rent and deposit tracking
- Electricity meter readings and billing
- Complaints and maintenance
- Food menus and announcements
- Property analytics and occupancy

## 🔐 Platform Architecture

HomiePG is designed as a multi-property platform.

Each property owner can manage multiple properties and invite wardens or managers to specific properties.

The backend will use role-based access and database-level security policies to ensure that users can only access information they are authorized to view.

## 🚧 Development Status

HomiePG is currently in the planning and early development stage.

- [x] Product concept and user roles
- [x] Initial UI prototype
- [x] Marketplace and management workflows defined
- [ ] Flutter application development
- [ ] Supabase database and authentication
- [ ] Property registration and listing
- [ ] PG discovery and search
- [ ] Enquiry and booking workflows
- [ ] Owner and warden management
- [ ] Tenant experience
- [ ] Testing and Android release

## 🎯 Vision

The goal is to make HomiePG a reliable platform connecting people looking for accommodation with the people who provide it.

From discovering a PG to managing everyday life after moving in, the entire experience should feel simpler, clearer and more connected.

**HomiePG — Find your place. Manage your space.**

---

*Built with the intention of making PG living and management a little less complicated.*