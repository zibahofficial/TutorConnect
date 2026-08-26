# Tutor Results

## Screen ID

P-03

## Role

Parent

## Purpose

This screen displays the matching tutors after the parent searches or filters.

## User Story Coverage

- PS-01: As a parent, I want to search for tutors, so that I can find suitable teaching support for my child.
- PS-02: As a parent, I want to filter tutors by subject, location, availability, experience, and price, so that I can narrow down the best options for my needs.

## Entry Point

This screen appears after the parent submits search criteria from Tutor Search.

## Mobile Wireframe

```text
┌────────────────────────────┐
│ Results (3 tutors)        │
├────────────────────────────┤
│ [Tutor Card 1]            │
│ Name: Ada Adebayo         │
│ Subject: Mathematics      │
│ Experience: 5 years       │
│ Location: Lagos           │
│ Availability: Weekdays    │
│ Price: ₦12,000            │
│ [View Profile]            │
│                            │
│ [Tutor Card 2]            │
│ Name: Tunde Okafor        │
│ Subject: English          │
│ Experience: 3 years       │
│ Location: Abuja           │
│ Availability: Evenings    │
│ Price: ₦10,000            │
│ [View Profile]            │
│                            │
│ [Tutor Card 3]            │
│ [View Profile]            │
└────────────────────────────┘
```

## Screen Elements

1. **Results Header**
- Purpose: Show the number of matching tutors.
- Content: Result count and search summary.

2. **Tutor Cards**
- Purpose: Display main details for each tutor.
- Content: Name, subject, experience, location, availability, price.

3. **Profile CTA**
- Purpose: Let the parent choose a tutor to review.
- Content: View Profile button within each card.

## Primary CTA

**View Profile**

Goes to: Tutor Profile

## Secondary Actions

- Adjust filters
- Return to search

## Notes

- This screen is a list view only; no advanced sorting or ranking beyond the MVP requirement.
