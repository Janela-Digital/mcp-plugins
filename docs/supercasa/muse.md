---
title: SUPERCASA for Muse
permalink: /supercasa/muse/
connector: supercasa
platform: muse
---

# SUPERCASA for Muse

<nav class="page-toc" aria-label="On this page">
<strong>On this page</strong>
<ol>
<li><a href="#about">About</a></li>
<li><a href="#availability">Availability and languages</a></li>
<li><a href="#getting-started">How to get started</a></li>
<li><a href="#capabilities">What you can do</a></li>
<li><a href="#examples">Usage examples</a></li>
<li><a href="#tools">Available tools</a></li>
<li><a href="#permissions">Authentication, data and limitations</a></li>
<li><a href="#support">Support and policies</a></li>
</ol>
</nav>

## 1. About
{: #about }

SUPERCASA helps you find properties for sale, rent or holiday rentals in Portugal, view listing details, contact advertisers and create property alerts from a conversation in Muse.

## 2. Availability and languages
{: #availability }

- **Property location:** Portugal.
- **Account:** not required for public search; required to contact advertisers and create alerts.
- **Documentation:** available in English.
- **Connector:** availability depends on the Muse connector directory review and on your account and region.

You can write requests in natural language. The language of this documentation does not change the language settings of Muse.

## 3. How to get started
{: #getting-started }

1. Open the **SUPERCASA** connector in the Muse connector directory, when it is listed.
2. Select **Connect** and review the requested permissions.
3. Write your request in natural language.
4. When requesting contact or an alert, sign in to SUPERCASA on the authorization screen.

Labels may vary with your Muse version.

## 4. What you can do
{: #capabilities }

- Search properties for sale, rent or holiday rentals by location and filters.
- Refine a search with new criteria.
- Read details and features of a returned listing.
- Contact the advertiser of a selected property.
- Create alerts using your authenticated account.
- Get portal, account and support guidance.

## 5. Usage examples
{: #examples }

### 1. Search and refine

**Request**

> Find two-bedroom apartments for sale in Lisbon under EUR 350,000.

**Expected result**

Listings matching your criteria, with the information and links returned by the portal. If no listings match, the assistant reports an empty search result.

**Follow-up:** "Show only those with a pool."

### 2. Read listing details

**Request**

> Show details of the second property in those results.

**Expected result**

Available details of the selected listing, without inventing features or availability.

### 3. Contact an advertiser

**Request**

> I want to contact the advertiser of this listing to ask about a viewing.

**Expected result**

The assistant uses the selected listing and your authenticated account to send the enquiry. It sends the enquiry only when you clearly ask to contact the advertiser, and it reports success only when the service confirms it.

### 4. Create an alert

**Request**

> Create an alert for this search.

**Expected result**

The assistant confirms the criteria and uses your authenticated account. It reports completion only after the service confirms creation.

### 5. Clarify a location

**Request**

> Find apartments to rent near me.

**Expected result**

The assistant asks for a concrete location. If the service returns several possible locations, it offers those options for selection before continuing.

## 6. Available tools
{: #tools }

| Tool | Purpose | Muse class |
| --- | --- | --- |
| `search_properties` | Search Portugal listings and developments and show the results as property cards. | Read |
| `get_property_details` | Read advertiser-published details for a selected listing ID or reference. | Read |
| `get_search_context` | Read supported operations, categories, search profiles, filters and pagination limits. | Read |
| `get_mcp_guidance` | Explain the connector's capabilities and how to get started. | Read |
| `get_supercasa_guidance` | Read official portal, account, rental-safety and support guidance. | Read |
| `render_listings_widget` | Show or compare selected listings from earlier results, when you ask. | Read |
| `submit_lead` | Send an enquiry to the selected listing's advertiser using the authenticated account. | Sensitive write |
| `create_alert` | Create a search alert, or an alert for similar properties based on one selected listing. | Write |

## 7. Authentication, data and limitations
{: #permissions }

### Authentication and permissions

Public search, listing details and guidance do not require a portal login. Contacting an advertiser and creating an alert require your SUPERCASA account through OAuth 2.0 with PKCE.

| Scope | Purpose |
| --- | --- |
| `property-interest:write` | Authorize advertiser-contact requests and property alerts. |
| `offline_access` | Allow the connector to refresh authorization without asking you to sign in for each request. |

Sign in on the authorization screen, never in the conversation. Contact and alert tools use the account's name, email and phone internally; the assistant should not ask you to type those details into chat.

Contacting an advertiser sends your name, email and phone to that advertiser and cannot be undone. Wait for the service's confirmation before treating an action as complete. If the outcome is uncertain, check before repeating it to avoid duplicates.

### Connector configuration

The MCP endpoint is `https://mcp.supercasa.pt/mcp`. Follow the connection steps shown by Muse and sign in to SUPERCASA when an action requires authorization. If authorization expires, reconnect through the connector.

### Data used

Searches send your location, operation, property category and requested filters to SUPERCASA. Listing lookups send the selected listing's identifiers. Results may include advertiser-provided descriptions, prices, locations, features, photographs and public listing links; these become available to the assistant.

Contact requests use your authenticated account's contact details, the selected listing and any approved message. Alerts use your account and the selected search or listing. Do not include unrelated personal information in search text or messages.

### Limitations

The connector searches listings in Portugal. It does not independently verify advertisers, property condition, legal status or availability. Results and prices reflect the information returned by the service at the time of the request. Search results are paginated; one page is not necessarily the full result set.

It does not publish or edit adverts, make payments, change account settings or complete a property transaction. A contact request is an enquiry, not a confirmed viewing or reservation. If no results match or a request fails, the assistant should report that outcome and must not make up listings or results.

## 8. Support and policies
{: #support }

- [SUPERCASA website](https://supercasa.pt){:target="_blank" rel="noopener"}
- [Support and contact](https://supercasa.pt/en-gb/contactos){:target="_blank" rel="noopener"}
- [Privacy policy](https://supercasa.pt/en-gb/politica-privacidade){:target="_blank" rel="noopener"}
- [Terms of use](https://supercasa.pt/en-gb/condicoes-utilizacao){:target="_blank" rel="noopener"}

For account or service issues, use the official support link. For connection or permission issues in Muse, contact Muse support.
