> **Staging reference.** Describes the staging environment (`/staging/billie`),
> which may be ahead of production. For production, see
> [DOCUMENTATION.md](DOCUMENTATION.md).

# Cegecom MEF LSO Sonata (Billie) API

**Last updated:** 15 December 2026

Serviceability, quoting and ordering for Connect-Ethernet (Carrier Ethernet) and
internet access, to the **MEF LSO Sonata Billie** release.

This is the reference for buyers integrating with us. In every example, a value in
angle brackets, such as `<ADDRESS_ID>`, is a **placeholder**: replace it, brackets
included, with your own value. See [About this document](#about-this-document) for
how the examples were checked.

**Latest change:** Upcoming (Breaking), address validation offers our address when the city is a quarter, and finds the building you meant first; also new, Connect-Ethernet as an EPL to our datacenters, with `GET /geographicSite` and `GET /enni` - see [Changelog](#changelog).

New here? Read the **Getting started** list under [Contents](#contents) in order: it
takes you from the products we sell to a placed order. The
[Reference](#what-we-require-of-a-request) sections after it are for looking things up.

---

## Contents

**Getting started** - read these in order the first time:

- [What this API is](#what-this-api-is)
- [Products and terms](#products-and-terms)
- [The flow](#the-flow)
- [Before you start](#before-you-start)
- [Base URL and authentication](#base-url-and-authentication)
- [Worked integration example](#worked-integration-example): Online-Business and
  Online-Corporate, step by step
- [Connect-Ethernet integration](#connect-ethernet-integration): step by step
  - [Connect-Ethernet quote](#connect-ethernet-quote)
  - [Connect-Ethernet order](#connect-ethernet-order)
- [EPL to a datacenter](#epl-to-a-datacenter): Connect-Ethernet without an ENNI
  - [EPL quote](#epl-quote)
  - [EPL order](#epl-order)
- [Retrieval and filtering](#retrieval-and-filtering)
  - [Recovering after a timeout](#recovering-after-a-timeout)

**Reference** - look things up here:

- [What we require of a request](#what-we-require-of-a-request)
  - [The MEF specification and optional fields](#the-mef-specification-and-optional-fields)
  - [Internet product configuration](#internet-product-configuration)
  - [IPv4 prefix options](#ipv4-prefix-options)
  - [The six ids](#the-six-ids)
- [Endpoints](#endpoints)
  - [Address validation](#address-validation)
  - [Retrieve an address](#retrieve-an-address)
  - [Datacenter sites](#datacenter-sites)
  - [Your ENNIs](#your-ennis)
  - [Product Offering Qualification](#product-offering-qualification)
  - [Quote](#quote)
  - [Decline a quote](#decline-a-quote)
  - [Product Order](#product-order)
  - [Product catalogue](#product-catalogue)
- [Errors](#errors)
- [Where we are narrower than MEF](#where-we-are-narrower-than-mef)
- [Not yet implemented](#not-yet-implemented)
- [About this document](#about-this-document)
- [Changelog](#changelog)

---

## What this API is

Four MEF Sonata APIs, served from one endpoint:

| API | What it answers |
|---|---|
| **Address Validation** (MEF 79) | is this address one we know, and what is its id |
| **Product Offering Qualification** (MEF 79) | can you deliver this product, to this address |
| **Quote** (MEF 80) | what would it cost, and for how long does that stand |
| **Product Order** (MEF 57.2) | deliver it |

**POQ and Quote are synchronous:** the response contains the result, rather than a
pending job. An Order response acknowledges the request; it does not mean delivery
is complete. Retrieve the order to follow subsequent state changes. Push notifications
are not served; see [Where we are narrower than MEF](#where-we-are-narrower-than-mef).

---

## Products and terms

We sell three products:

| Product | What it is | Delivered over |
|---|---|---|
| **Online-Business** | internet access, with a download rate and a lower upload rate (for example 1000/500 Mbps) | shared access |
| **Online-Corporate** | internet access, with one rate in both directions | Cegecom fibre where it reaches the address, otherwise shared access |
| **Connect-Ethernet** | a point-to-point Ethernet connection from your end customer's site to your own network: handed over on your ENNI, or at one of our datacenters | Cegecom fibre |

Online-Business and Online-Corporate are the **internet products**; Connect-Ethernet is
our **Carrier Ethernet** product. MEF models Connect-Ethernet as two parts, an
**Access E-Line** (the connection) and an **Operator UNI** (the port at the customer's
site), and you send both: see [Connect-Ethernet integration](#connect-ethernet-integration).
Without an ENNI with us, Connect-Ethernet is an **EPL** to one of our datacenters
instead: a line with a **Subscriber UNI** at each end, and an optional
**cross-connect** in the datacenter. See [EPL to a datacenter](#epl-to-a-datacenter).

**Names in requests.** This document calls each product by its name above. In a
request, the product is chosen by `productConfiguration.@type` and
`productOffering.id`:

| Product | Offering ids | `@type` |
|---|---|---|
| Online-Business | `ONLINE-BUSINESS-*` | `BROADBAND` |
| Online-Corporate | `ONLINE-CORPORATE-*` | `DIA` |
| Connect-Ethernet, the Access E-Line | `CONNECT-ETHERNET-*` | the Access E-Line URN, e.g. `urn:mef:lso:spec:sonata:access-eline:v2.0.0:poq` |
| Connect-Ethernet, the Operator UNI | `CONNECT-ETHERNET-UNI`: supplied with the connection and not charged | the Operator UNI URN, e.g. `urn:mef:lso:spec:sonata:carrier-ethernet-operator-uni:v2.0.0:poq` |
| Connect-Ethernet, the EPL | `CONNECT-ETHERNET-*`, the same ids as the Access E-Line | the EPL URN, e.g. `urn:mef:lso:spec:cantata-sonata:epl:v0.1.0:poq` |
| Connect-Ethernet, the Subscriber UNI | `CONNECT-ETHERNET-UNI`: supplied with the EPL and not charged | the Subscriber UNI URN, e.g. `urn:mef:lso:spec:cantata-sonata:carrier-ethernet-subscriber-uni:v0.1.0:poq` |
| Cross-connect, an option of the EPL | `CROSS-CONNECT` | `CROSS_CONNECT` |

For Connect-Ethernet, `@type` must be the URN, ending in the endpoint you call
(`:poq`, `:quote` or `:order`). Our internal names `ACCESS_ELINE` and `OPERATOR_UNI`
are refused with `422 invalidValue`, and the message gives the URN to send.

The catalogue decides what is sold, and it is keyed on `(offering, term)`. An offering
is found only under its own product: an `ONLINE-BUSINESS-*` id on a `DIA` item is
`422 referenceNotFound`.

The number in the name is the rate in Mbps, and the bandwidth you state must match it.
State it with `irUnits` in MEF's spelling, upper case: `MBPS` (also `BPS`, `KBPS`,
`GBPS`, `TBPS`). Any other spelling, `mbps` included, is `422 invalidValue`.
`ONLINE-BUSINESS-1000/500` is asymmetric — 1000 down, 500 up; the others are symmetric.
The contract terms each offering can be quoted for are listed by
[`GET /productOffering`](#product-catalogue); they can change without an API release.

Asking for a term an offering does not have is `422 referenceNotFound`, and the message
names the terms it does have.

The table explains the naming; [`GET /productOffering`](#product-catalogue) is the
authoritative list of the offerings, terms and options you can quote.

---

## The flow

```
  POST /geographicAddressValidation   ->  addressId
  POST /productOfferingQualification  ->  POQ_...   + serviceability per item
  POST /quote                         ->  Quote_... + price per item
  POST /productOrder                  ->  Order_... and the quote becomes `accepted`
```

Each step references the one before it. The references are checked: a quote naming a
qualification that is not yours, or an order naming a quote item that does not exist,
is refused rather than accepted and reconciled later.

**Identifiers.** We assign `POQ_…`, `Quote_…` and `Order_…`, and those are what you send
back on the next step. You may also set your own `externalId` on POQ, Quote and Order; it is
optional, we store it, and you can filter listings by it. It is *not* an identifier we
resolve — `GET /quote/{id}` wants our id.

---

## Before you start

You need these from Cegecom before your first request:

| What | Used for |
|---|---|
| your environment: staging for integration and testing, main for production | the [base URL](#base-url-and-authentication) |
| an API key for that environment | the `x-api-key` header on every request |
| the products, terms and options agreed for your account | they appear in [`GET /productOffering`](#product-catalogue) once set up |
| **Connect-Ethernet only:** your ENNI reference, assigned to your API key | `<ENNI_ID>` in every Connect-Ethernet request; [`GET /enni`](#your-ennis) lists yours |
| **Connect-Ethernet only:** the S-VLANs and the UNI's physical link to use | the [Connect-Ethernet configuration](#connect-ethernet-integration) |

Then start with the [worked integration example](#worked-integration-example), or, for
Connect-Ethernet, with [Connect-Ethernet integration](#connect-ethernet-integration).
Each step there links to the reference sections further down when you need detail.

---

## Base URL and authentication

```
https://<host>/<stage>/billie
```

Use the host and stage listed in the documentation repository's README for your
chosen environment. Use its main or staging reference accordingly.

Every request needs an API key:

```
x-api-key: <your key>
```

The key identifies you. Everything you create is scoped to it: you cannot read, quote
against, or order another buyer's records, and an `externalId` only has to be unique
among **your** records.

Use the API key **value** in the header; do not send its identifier as a credential.
Send `Content-Type: application/json` on POST requests. Keep keys out of source code
and logs. Use the same buyer credentials throughout a linked flow.

A missing or unknown key is rejected with HTTP 403 and the body
`{"message": "Forbidden"}`. That answer comes from the gateway in front of the service,
so it does not have the shape described under [Errors](#errors).

---

## Worked integration example

This example requests Online-Business at 1000 Mbps down / 500 Mbps up for 12 months.

**For Online-Corporate, follow the same steps** with three changes to every item's
`product`, in the POQ, the quote and the order alike:

| | Online-Business (this example) | Online-Corporate |
|---|---|---|
| `productConfiguration.@type` | `BROADBAND` | `DIA` |
| `productOffering.id` | `ONLINE-BUSINESS-1000/500`: download / upload | `ONLINE-CORPORATE-200`: one rate, both directions |
| egress and ingress `irValue` | `1000` and `500` | both `200` |

Everything else, the IPv4 prefix options included, is the same. Take the offering ids
and terms from [`GET /productOffering`](#product-catalogue).
Confirm the offering and term with Cegecom; an example does not establish that a
product is available at your address. Requests and responses are illustrative: the
responses were captured on staging, with ids, S-VLANs and amounts replaced.

**Placeholders are in angle brackets.** Replace each one, brackets included, with the
value from your own flow before you send the request; none of them is a value to
send as written:

| Placeholder | Replace with |
|---|---|
| `<host>`, `<stage>` | your environment's host and stage |
| `<ADDRESS_ID>` | `bestMatchGeographicAddress.id` from step 1 |
| `<POQ_ID>` | the top-level `id` of the POQ response in step 2 |
| `<QUOTE_ID>` | the top-level `id` of the quote response in step 3 |
| `<ORDER_ID>` | the top-level `id` of the order response in step 4 |

For example, `"id": "<ADDRESS_ID>"` becomes `"id": "696001016240100010"`. Treat
returned ids as opaque strings and send them back exactly as received. In the example
responses, these placeholders stand where your own ids will appear.

The other values are either examples you may change, such as the address, the contact
details (use your own), the item ids and the `externalId`, or fixed values to send as
shown, such as `@type` and `action`: see
[About this document](#about-this-document) for the full list. An `externalId`
must be new for each POQ, quote or order you create, so change it before repeating a
step.

**Item ids are yours.** The examples name each step's item after its step
(`poq-item-1`, `quote-item-1`, `order-item-1`) to show which item a reference points
at. You may choose any ids, as long as each reference repeats the id of the item it
names.

The shell commands below use Bash and `curl`. `$POQ_ID`, `$QUOTE_ID` and `$ORDER_ID`
in them are shell variables: set them to the returned ids, for example
`POQ_ID="<the returned POQ id>"`. They are not substituted into the JSON files;
replace the placeholders in each file yourself. Set your assigned URL and API key:

```bash
BASE="https://<host>/<stage>/billie"
KEY="<your API key value>"
```

### 1. Validate the address

Save this as `address-request.json`, replacing the address with the installation
address you want to validate:

```json
{
  "provideAlternative": true,
  "submittedGeographicAddress": {
    "@type": "FieldedAddress",
    "streetName": "Rue de Gibraltar",
    "streetNr": "18",
    "postcode": "1624",
    "city": "Luxembourg",
    "country": "Luxembourg"
  }
}
```

```bash
curl -sS -X POST "$BASE/geographicAddressValidation" \
  -H "x-api-key: $KEY" -H "Content-Type: application/json" \
  --data-binary @address-request.json
```

For `validationResult: "success"`, copy `bestMatchGeographicAddress.id` to
`<ADDRESS_ID>`. The response:

```json
{
  "validationResult": "success",
  "provideAlternative": true,
  "submittedGeographicAddress": {
    "@type": "FieldedAddress",
    "streetName": "Rue de Gibraltar",
    "streetNr": "18",
    "postcode": "1624",
    "city": "Luxembourg",
    "country": "Luxembourg"
  },
  "bestMatchGeographicAddress": {
    "id": "<ADDRESS_ID>",
    "href": "https://<host>/<stage>/billie/geographicAddress/<ADDRESS_ID>",
    "@type": "FieldedAddress",
    "streetName": "RUE DE GIBRALTAR",
    "streetNr": "18",
    "postcode": "1624",
    "city": "LUXEMBOURG",
    "country": "Luxembourg",
    "hasPublicSite": false,
    "allowsNewSite": true
  },
  "alternateGeographicAddress": []
}
```

An HTTP 200 alone does not mean the address matched. Check `validationResult`:
`partial` means no match but alternatives in `alternateGeographicAddress` - review
one before using its id; `fail` means neither, and there is no id to continue with.

**For a flat, office or room** rather than the whole building, add its floor and
apartment to `submittedGeographicAddress`:

```json
{
  "geographicSubAddress": {
    "levelType": "FLOOR", "levelNumber": "3",
    "subUnit": [{ "subUnitType": "FLAT", "subUnitNumber": "302" }]
  }
}
```

A `success` then names the unit, e.g. `696001023500100002#0000011`. Use that id as
`<ADDRESS_ID>` in every step below, exactly as a building id. A `partial` lists the
building and its units on that floor: choose one. See
[Floors, flats and rooms](#address-validation) for how units are matched.

### 2. Qualify the product

Save this as `poq-request.json`, replacing `<ADDRESS_ID>`:

```json
{
  "externalId": "buyer-demo-poq-001",
  "instantSyncQualification": true,
  "provideAlternative": false,
  "relatedContactInformation": [
    {
      "role": "buyerContactInformation",
      "name": "Integration Contact",
      "number": "+352123456789",
      "emailAddress": "integration@example.com"
    }
  ],
  "productOfferingQualificationItem": [
    {
      "id": "poq-item-1",
      "action": "add",
      "product": {
        "productOffering": {
          "id": "ONLINE-BUSINESS-1000/500"
        },
        "place": [
          {
            "id": "<ADDRESS_ID>",
            "@type": "GeographicAddressRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "BROADBAND",
          "ipUni": {
            "egressBandwidthProfileEnvelope": {
              "cir": {
                "irValue": 1000,
                "irUnits": "MBPS"
              }
            },
            "ingressBandwidthProfileEnvelope": {
              "cir": {
                "irValue": 500,
                "irUnits": "MBPS"
              }
            }
          }
        }
      }
    }
  ]
}
```

```bash
curl -sS -X POST "$BASE/productOfferingQualification" \
  -H "x-api-key: $KEY" -H "Content-Type: application/json" \
  --data-binary @poq-request.json
```

Use the top-level response `id` as `<POQ_ID>`, and keep the item id `poq-item-1`: the
quote names both.
Check the item's `serviceabilityConfidence`, `subjectToFeasibilityCheck` and
`installationInterval`. Read both `amount` and `units`; do not assume the interval
is always expressed in days. A completed POQ (`done.ready`) means the assessment
is finished; it does not mean every item is green. Discuss yellow results with
Cegecom before committing to delivery. A red result is not a serviceable offering and
carries no `installationInterval`; contact Cegecom for manual verification.

Our seller contact is added to `relatedContactInformation`, and `wanIpv4Prefix: "/30"`
to the configuration because no WAN prefix was asked for. `guaranteedUntilDate` is
how long a quote may rely on this answer.

<details>
<summary>Example response (<code>201 Created</code>)</summary>

```json
{
  "id": "<POQ_ID>",
  "href": "https://<host>/<stage>/billie/productOfferingQualification/<POQ_ID>",
  "externalId": "buyer-demo-poq-001",
  "state": "done.ready",
  "instantSyncQualification": true,
  "provideAlternative": false,
  "effectiveQualificationDate": "2026-11-30T13:07:22.608620Z",
  "expectedPOQCompletionDate": "2026-11-30T13:07:22.608620Z",
  "relatedContactInformation": [
    {
      "role": "buyerContactInformation",
      "name": "Integration Contact",
      "number": "+352123456789",
      "emailAddress": "integration@example.com"
    },
    {
      "role": "sellerContactInformation",
      "name": "Cegecom Sales",
      "organization": "Cegecom",
      "number": "+352264991",
      "emailAddress": "sales@cegecom.lu",
      "postalAddress": {
        "@type": "FieldedAddress",
        "role": "postalAddress",
        "streetName": "Rue Jean Piret",
        "streetNr": "3",
        "postcode": "2350",
        "locality": "Gasperich",
        "city": "Luxembourg",
        "country": "Luxembourg"
      }
    }
  ],
  "productOfferingQualificationItem": [
    {
      "id": "poq-item-1",
      "action": "add",
      "state": "done.ready",
      "serviceabilityConfidence": "green",
      "serviceabilityConfidenceReason": "Serviceable (bitstream profile available)",
      "subjectToFeasibilityCheck": false,
      "alternateProductOfferingProposal": [],
      "installationInterval": {
        "amount": 40,
        "units": "businessDays"
      },
      "guaranteedUntilDate": "2027-11-30T13:07:22.608591Z",
      "product": {
        "productOffering": {
          "id": "ONLINE-BUSINESS-1000/500"
        },
        "place": [
          {
            "id": "<ADDRESS_ID>",
            "@type": "GeographicAddressRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "BROADBAND",
          "ipUni": {
            "egressBandwidthProfileEnvelope": {
              "cir": {
                "irValue": 1000,
                "irUnits": "MBPS"
              }
            },
            "ingressBandwidthProfileEnvelope": {
              "cir": {
                "irValue": 500,
                "irUnits": "MBPS"
              }
            }
          },
          "wanIpv4Prefix": "/30"
        }
      },
      "terminationError": [],
      "stateChange": [
        {
          "state": "done.ready",
          "changeReason": "POQ item processing completed.",
          "changeDate": "2026-11-30T13:07:18.228495+00:00"
        }
      ]
    }
  ],
  "stateChange": [
    {
      "state": "done.ready",
      "changeReason": "POQ processing completed",
      "changeDate": "2026-11-30T13:07:22.608620Z"
    }
  ]
}
```

</details>

### 3. Request a quote

Save this as `quote-request.json`, replacing `<ADDRESS_ID>` and `<POQ_ID>`:

```json
{
  "externalId": "buyer-demo-quote-001",
  "buyerRequestedQuoteLevel": "firm",
  "instantSyncQuote": true,
  "relatedContactInformation": [
    {
      "role": "buyerContactInformation",
      "name": "Integration Contact",
      "number": "+352123456789",
      "emailAddress": "integration@example.com"
    }
  ],
  "quoteItem": [
    {
      "id": "quote-item-1",
      "action": "add",
      "productOfferingQualificationItem": {
        "id": "poq-item-1",
        "productOfferingQualificationId": "<POQ_ID>"
      },
      "requestedQuoteItemTerm": {
        "duration": {
          "amount": 12,
          "units": "calendarMonths"
        }
      },
      "product": {
        "productOffering": {
          "id": "ONLINE-BUSINESS-1000/500"
        },
        "place": [
          {
            "id": "<ADDRESS_ID>",
            "@type": "GeographicAddressRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "BROADBAND",
          "ipUni": {
            "egressBandwidthProfileEnvelope": {
              "cir": {
                "irValue": 1000,
                "irUnits": "MBPS"
              }
            },
            "ingressBandwidthProfileEnvelope": {
              "cir": {
                "irValue": 500,
                "irUnits": "MBPS"
              }
            }
          }
        }
      }
    }
  ]
}
```

```bash
curl -sS -X POST "$BASE/quote" \
  -H "x-api-key: $KEY" -H "Content-Type: application/json" \
  --data-binary @quote-request.json
```

The POQ reference needs both halves: `productOfferingQualificationId` (`<POQ_ID>`)
and the POQ item's `id` (`poq-item-1`). Use the quote's top-level `id` as
`<QUOTE_ID>`, and keep its item id `quote-item-1`: the order names both.
Review the returned prices, currency, term, quote level, installation interval and
validity window. Use the returned figures; no fixed price is implied by this example.

`quoteItemPrice` holds one `nonRecurring` (installation) and one `recurring`
(monthly) charge, without tax (`dutyFreeAmount`). `quoteLevel` is `firm` because
the POQ item was green.

<details>
<summary>Example response (<code>201 Created</code>)</summary>

```json
{
  "id": "<QUOTE_ID>",
  "href": "https://<host>/<stage>/billie/quote/<QUOTE_ID>",
  "externalId": "buyer-demo-quote-001",
  "state": "approved.orderable",
  "quoteLevel": "firm",
  "buyerRequestedQuoteLevel": "firm",
  "instantSyncQuote": true,
  "effectiveQuoteCompletionDate": "2026-11-30T13:07:35.228200Z",
  "expectedQuoteCompletionDate": "2026-11-30T13:09:35.228200Z",
  "quoteDate": "2026-11-30T13:07:35.228200Z",
  "validFor": {
    "startDateTime": "2026-11-30T13:07:35.228200Z",
    "endDateTime": "2027-02-28T13:07:35.228200Z"
  },
  "relatedContactInformation": [
    {
      "role": "buyerContactInformation",
      "name": "Integration Contact",
      "number": "+352123456789",
      "emailAddress": "integration@example.com"
    },
    {
      "role": "sellerContactInformation",
      "name": "Cegecom Sales",
      "organization": "Cegecom",
      "number": "+352264991",
      "emailAddress": "sales@cegecom.lu",
      "postalAddress": {
        "@type": "FieldedAddress",
        "role": "postalAddress",
        "streetName": "Rue Jean Piret",
        "streetNr": "3",
        "postcode": "2350",
        "locality": "Gasperich",
        "city": "Luxembourg",
        "country": "Luxembourg"
      }
    }
  ],
  "note": [],
  "quoteItem": [
    {
      "id": "quote-item-1",
      "action": "add",
      "state": "approved.orderable",
      "productOfferingQualificationItem": {
        "id": "poq-item-1",
        "productOfferingQualificationId": "<POQ_ID>"
      },
      "quoteItemRelationship": [],
      "subjectToFeasibilityCheck": false,
      "quoteItemInstallationInterval": {
        "amount": 40,
        "units": "businessDays"
      },
      "requestedQuoteItemTerm": {
        "duration": {
          "amount": 12,
          "units": "calendarMonths"
        }
      },
      "quoteItemTerm": [
        {
          "duration": {
            "amount": 12,
            "units": "calendarMonths"
          },
          "rollInterval": {
            "amount": 1,
            "units": "calendarMonths"
          }
        }
      ],
      "quoteItemPrice": [
        {
          "name": "Installation Fee",
          "description": "One-time installation and setup fee",
          "priceType": "nonRecurring",
          "price": {
            "dutyFreeAmount": {
              "value": 100.0,
              "unit": "EUR"
            }
          }
        },
        {
          "name": "Monthly Service Fee",
          "description": "1000/500 Mbps service monthly fee",
          "priceType": "recurring",
          "recurringChargePeriod": "month",
          "price": {
            "dutyFreeAmount": {
              "value": 50.0,
              "unit": "EUR"
            }
          }
        }
      ],
      "product": {
        "productOffering": {
          "id": "ONLINE-BUSINESS-1000/500"
        },
        "place": [
          {
            "id": "<ADDRESS_ID>",
            "@type": "GeographicAddressRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productRelationship": [],
        "productConfiguration": {
          "@type": "BROADBAND",
          "ipUni": {
            "egressBandwidthProfileEnvelope": {
              "cir": {
                "irValue": 1000,
                "irUnits": "MBPS"
              }
            },
            "ingressBandwidthProfileEnvelope": {
              "cir": {
                "irValue": 500,
                "irUnits": "MBPS"
              }
            }
          },
          "wanIpv4Prefix": "/30"
        }
      },
      "relatedContactInformation": [],
      "note": [],
      "terminationError": []
    }
  ],
  "stateChange": [
    {
      "state": "approved.orderable",
      "changeDate": "2026-11-30T13:07:35.228200Z",
      "changeReason": "Quote processing completed successfully."
    }
  ]
}
```

</details>

### 4. Place an order

**This step places an order and accepts its quote.** Run it only when you intend
to order, using the agreed integration environment for testing.

Save this as `order-request.json`, replacing `<ADDRESS_ID>` and `<QUOTE_ID>`:

```json
{
  "externalId": "buyer-demo-order-001",
  "relatedContactInformation": [
    {
      "role": "productOrderContact",
      "name": "Integration Contact",
      "emailAddress": "integration@example.com",
      "number": "+352123456789"
    }
  ],
  "productOrderItem": [
    {
      "id": "order-item-1",
      "action": "add",
      "quoteItem": {
        "id": "quote-item-1",
        "quoteId": "<QUOTE_ID>"
      },
      "product": {
        "productOffering": {
          "id": "ONLINE-BUSINESS-1000/500"
        },
        "place": [
          {
            "id": "<ADDRESS_ID>",
            "@type": "GeographicAddressRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "BROADBAND",
          "ipUni": {
            "egressBandwidthProfileEnvelope": {
              "cir": {
                "irValue": 1000,
                "irUnits": "MBPS"
              }
            },
            "ingressBandwidthProfileEnvelope": {
              "cir": {
                "irValue": 500,
                "irUnits": "MBPS"
              }
            }
          }
        }
      }
    }
  ]
}
```

```bash
curl -sS -X POST "$BASE/productOrder" \
  -H "x-api-key: $KEY" -H "Content-Type: application/json" \
  --data-binary @order-request.json
```

The `product` is the quote item's, repeated in full: a quote reference alone is not
enough. See [the same product through the flow](#the-same-product-through-the-flow).

<details>
<summary>Example response (<code>201 Created</code>)</summary>

```json
{
  "id": "<ORDER_ID>",
  "href": "https://<host>/<stage>/billie/productOrder/<ORDER_ID>",
  "externalId": "buyer-demo-order-001",
  "state": "acknowledged",
  "orderDate": "2026-11-30T13:07:36.007931+00:00",
  "relatedContactInformation": [
    {
      "role": "productOrderContact",
      "name": "Integration Contact",
      "emailAddress": "integration@example.com",
      "number": "+352123456789"
    },
    {
      "role": "sellerContact",
      "name": "Cegecom Sales",
      "organization": "Cegecom",
      "number": "+352264991",
      "emailAddress": "sales@cegecom.lu",
      "postalAddress": {
        "@type": "FieldedAddress",
        "role": "postalAddress",
        "streetName": "Rue Jean Piret",
        "streetNr": "3",
        "postcode": "2350",
        "locality": "Gasperich",
        "city": "Luxembourg",
        "country": "Luxembourg"
      }
    }
  ],
  "note": [],
  "productOrderItem": [
    {
      "id": "order-item-1",
      "action": "add",
      "state": "acknowledged",
      "quoteItem": {
        "id": "quote-item-1",
        "quoteId": "<QUOTE_ID>"
      },
      "product": {
        "productOffering": {
          "id": "ONLINE-BUSINESS-1000/500"
        },
        "place": [
          {
            "id": "<ADDRESS_ID>",
            "@type": "GeographicAddressRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "BROADBAND",
          "ipUni": {
            "egressBandwidthProfileEnvelope": {
              "cir": {
                "irValue": 1000,
                "irUnits": "MBPS"
              }
            },
            "ingressBandwidthProfileEnvelope": {
              "cir": {
                "irValue": 500,
                "irUnits": "MBPS"
              }
            }
          },
          "wanIpv4Prefix": "/30"
        }
      }
    }
  ],
  "stateChange": [
    {
      "state": "acknowledged",
      "reason": "Order received",
      "changeDate": "2026-11-30T13:07:36.007931+00:00"
    }
  ]
}
```

</details>

The initial order response has `state: "acknowledged"`. Copy its top-level `id` to
`<ORDER_ID>`; acknowledgment means receipt, not completion of provisioning.
The referenced quote moves to `accepted`. Retrieve the order to follow delivery:

```bash
curl -sS "$BASE/productOrder/$ORDER_ID" -H "x-api-key: $KEY"
```

The order then moves to `inProgress` and, once delivered, `completed`. See
[Order states](#order-states) for every state and how often to check.

### 5. Decline an unneeded quote instead of ordering it

For an orderable quote that you have not ordered, save this as `decline-request.json`:

```json
{ "quoteId": "<QUOTE_ID>", "reason": "Alternative offer selected" }
```

```bash
curl -sS -X POST "$BASE/rejectQuote" \
  -H "x-api-key: $KEY" -H "Content-Type: application/json" \
  --data-binary @decline-request.json
```

Declining is an alternative to ordering, not a way to undo step 4. An accepted quote
cannot be declined. Retrieve the quote to confirm its resulting state.

---

<a id="carrier-ethernet-integration"></a>

## Connect-Ethernet integration

Connect-Ethernet carries Ethernet traffic between your end customer's site and your own
network, over Cegecom fibre:

```
  end customer's site                    Cegecom                     your network
  +-----------------+      UNI      +----------------+     ENNI     +------------+
  |  customer kit   |---------------|  Access E-Line |--------------|  your kit  |
  +-----------------+  CE-VLAN 200  +----------------+  S-VLAN 100  +------------+
```

| Term | What it is | Where it is in the request |
|---|---|---|
| **UNI** (Operator UNI) | the port we install at the customer's site | its own item, with the site as its `place` |
| **Access E-Line** | the connection from that UNI to your ENNI, at one rate | its own item, pointing at the UNI item with `UNI_REFERENCE` |
| **ENNI** | the existing handover between Cegecom's network and yours | `<ENNI_ID>`, named with `ENNI_REFERENCE` on the Access E-Line |
| **S-VLAN** | the VLAN that tells this E-Line's traffic apart from others on your ENNI | `enniEp.ovcEndPointMap.ovcEndPointMapFormE` |
| **CE-VLAN** | the customer's VLAN at the UNI | `uniEp.ovcEndPointMap.ovcEndPointMapFormU` |

So every Connect-Ethernet POQ, quote and order has **two items**, the UNI and the
Access E-Line, and the examples name them `...-uni` and `...-eline`. The rate is stated
twice on the Access E-Line, as upload at the UNI and as download at the ENNI. The
fields we act on are listed under
[The MEF specification and optional fields](#the-mef-specification-and-optional-fields).

Validate the address first, exactly as in
[step 1 of the worked example](#1-validate-the-address).

The examples follow the [worked integration example](#worked-integration-example)'s
convention: replace every value in angle brackets, brackets included. Besides
`<ADDRESS_ID>`, this flow uses:

| Placeholder | Replace with |
|---|---|
| `<ENNI_ID>` | your handover reference, exactly as Cegecom supplied it |
| `<CE_POQ_ID>` | the top-level `id` of the POQ response below |
| `<CE_QUOTE_ID>` | the top-level `id` of the quote response |
| `<CE_ORDER_ID>` | the top-level `id` of the order response |

An Access E-Line is quoted with the Operator UNI it terminates on. The POQ may ask
in specification mode; use Cegecom's agreed specification identifiers and handover
reference. The current names used by this API are `UNISpec` and `ELineSpec`.
The following 100 Mbps symmetric POQ is a complete request template. Replace
`<ADDRESS_ID>` and `<ENNI_ID>`; the VLAN values and physical link are examples
and must match the service agreed with Cegecom. The ENNI S-VLAN (`100` below) must
be free on your ENNI; see
[S-VLANs on the ENNI](#s-vlans-on-the-enni).

```json
{
  "externalId": "buyer-demo-ce-poq-001",
  "instantSyncQualification": true,
  "provideAlternative": false,
  "relatedContactInformation": [
    {
      "role": "buyerContactInformation",
      "name": "Integration Contact",
      "number": "+352123456789",
      "emailAddress": "integration@example.com"
    }
  ],
  "productOfferingQualificationItem": [
    {
      "id": "poq-uni",
      "action": "add",
      "product": {
        "productSpecification": {
          "id": "UNISpec"
        },
        "place": [
          {
            "id": "<ADDRESS_ID>",
            "@type": "GeographicSiteRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:sonata:carrier-ethernet-operator-uni:v2.0.0:poq",
          "listofPhysicalLinks": [
            {
              "id": "LC__1000BASE_LX",
              "uniConnectorType": "LC",
              "physicalLink": "1000BASE_LX"
            }
          ]
        }
      }
    },
    {
      "id": "poq-eline",
      "action": "add",
      "qualificationItemRelationship": [
        {
          "id": "poq-uni",
          "relationshipType": "UNI_REFERENCE"
        }
      ],
      "product": {
        "productSpecification": {
          "id": "ELineSpec"
        },
        "productRelationship": [
          {
            "id": "<ENNI_ID>",
            "relationshipType": "ENNI_REFERENCE"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:sonata:access-eline:v2.0.0:poq",
          "listOfClassOfServiceNames": [
            "Basic"
          ],
          "uniEp": {
            "ovcEndPointMap": {
              "mapType": "FORM_U",
              "ovcEndPointMapFormU": [
                200
              ]
            },
            "ingressBandwidthProfilePerClassOfServiceName": [
              {
                "classOfServiceName": "Basic",
                "bwpFlow": {
                  "cir": {
                    "irValue": 100,
                    "irUnits": "MBPS"
                  },
                  "envelopeId": "1234567890"
                }
              }
            ]
          },
          "enniEp": {
            "ovcEndPointMap": {
              "mapType": "FORM_E",
              "ovcEndPointMapFormE": [
                100
              ]
            },
            "ingressBandwidthProfilePerClassOfServiceName": [
              {
                "classOfServiceName": "Basic",
                "bwpFlow": {
                  "cir": {
                    "irValue": 100,
                    "irUnits": "MBPS"
                  },
                  "envelopeId": "1234567890"
                }
              }
            ]
          }
        }
      }
    }
  ]
}
```

`qualificationItemRelationship` on item `poq-eline` points to item `poq-uni`, letting
the E-Line use the UNI's installation location. `productRelationship` names the
existing ENNI, not another request item. The ENNI must be authorised for the API key
used for the request; ask your Cegecom contact to associate the handover with your
credentials. An unknown or
unauthorised ENNI returns `422 referenceNotFound`.

Save the POQ template as `ce-poq-request.json` and submit it:

```bash
curl -sS -X POST "$BASE/productOfferingQualification" \
  -H "x-api-key: $KEY" -H "Content-Type: application/json" \
  --data-binary @ce-poq-request.json
```

Keep both item results and use the top-level POQ `id` as `<CE_POQ_ID>`.
Where Cegecom supplies a composite ENNI reference, use the complete
`<buyer-ref>#<seller-ref>` value as `<ENNI_ID>`.

In specification mode the answer names the offering we chose for each item, in
`product.productOffering.id`: `CONNECT-ETHERNET-UNI` and `CONNECT-ETHERNET-100` here.
Those are the ids the quote must name.

<details>
<summary>Example response (<code>201 Created</code>)</summary>

```json
{
  "id": "<CE_POQ_ID>",
  "href": "https://<host>/<stage>/billie/productOfferingQualification/<CE_POQ_ID>",
  "externalId": "buyer-demo-ce-poq-001",
  "state": "done.ready",
  "instantSyncQualification": true,
  "provideAlternative": false,
  "effectiveQualificationDate": "2026-11-26T14:56:30.108528Z",
  "expectedPOQCompletionDate": "2026-11-26T14:56:30.108528Z",
  "relatedContactInformation": [
    {
      "role": "buyerContactInformation",
      "name": "Integration Contact",
      "number": "+352123456789",
      "emailAddress": "integration@example.com"
    },
    {
      "role": "sellerContactInformation",
      "name": "Cegecom Sales",
      "organization": "Cegecom",
      "number": "+352264991",
      "emailAddress": "sales@cegecom.lu",
      "postalAddress": {
        "@type": "FieldedAddress",
        "role": "postalAddress",
        "streetName": "Rue Jean Piret",
        "streetNr": "3",
        "postcode": "2350",
        "locality": "Gasperich",
        "city": "Luxembourg",
        "country": "Luxembourg"
      }
    }
  ],
  "productOfferingQualificationItem": [
    {
      "id": "poq-uni",
      "action": "add",
      "state": "done.ready",
      "serviceabilityConfidence": "green",
      "serviceabilityConfidenceReason": "Serviceable (fiber in service)",
      "subjectToFeasibilityCheck": false,
      "alternateProductOfferingProposal": [],
      "installationInterval": {
        "amount": 40,
        "units": "businessDays"
      },
      "guaranteedUntilDate": "2027-11-26T14:56:29.708307Z",
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-UNI"
        },
        "productSpecification": {
          "id": "UNISpec"
        },
        "place": [
          {
            "id": "<ADDRESS_ID>",
            "@type": "GeographicSiteRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:sonata:carrier-ethernet-operator-uni:v2.0.0:poq",
          "listofPhysicalLinks": [
            {
              "id": "LC__1000BASE_LX",
              "uniConnectorType": "LC",
              "physicalLink": "1000BASE_LX"
            }
          ]
        }
      },
      "terminationError": [],
      "stateChange": [
        {
          "state": "done.ready",
          "changeReason": "POQ item processing completed.",
          "changeDate": "2026-11-26T14:56:29.308376+00:00"
        }
      ]
    },
    {
      "id": "poq-eline",
      "action": "add",
      "state": "done.ready",
      "qualificationItemRelationship": [
        {
          "id": "poq-uni",
          "relationshipType": "UNI_REFERENCE"
        }
      ],
      "serviceabilityConfidence": "green",
      "serviceabilityConfidenceReason": "On-Net",
      "subjectToFeasibilityCheck": false,
      "alternateProductOfferingProposal": [],
      "installationInterval": {
        "amount": 40,
        "units": "businessDays"
      },
      "guaranteedUntilDate": "2027-11-26T14:56:30.108501Z",
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-100"
        },
        "productSpecification": {
          "id": "ELineSpec"
        },
        "productRelationship": [
          {
            "id": "<ENNI_ID>",
            "relationshipType": "ENNI_REFERENCE"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:sonata:access-eline:v2.0.0:poq",
          "listOfClassOfServiceNames": [
            "Basic"
          ],
          "uniEp": {
            "ovcEndPointMap": {
              "mapType": "FORM_U",
              "ovcEndPointMapFormU": [
                200
              ]
            },
            "ingressBandwidthProfilePerClassOfServiceName": [
              {
                "classOfServiceName": "Basic",
                "bwpFlow": {
                  "cir": {
                    "irValue": 100,
                    "irUnits": "MBPS"
                  },
                  "envelopeId": "1234567890"
                }
              }
            ]
          },
          "enniEp": {
            "ovcEndPointMap": {
              "mapType": "FORM_E",
              "ovcEndPointMapFormE": [
                100
              ]
            },
            "ingressBandwidthProfilePerClassOfServiceName": [
              {
                "classOfServiceName": "Basic",
                "bwpFlow": {
                  "cir": {
                    "irValue": 100,
                    "irUnits": "MBPS"
                  },
                  "envelopeId": "1234567890"
                }
              }
            ]
          }
        }
      },
      "terminationError": [],
      "stateChange": [
        {
          "state": "done.ready",
          "changeReason": "POQ item processing completed.",
          "changeDate": "2026-11-26T14:56:29.308376+00:00"
        }
      ]
    }
  ],
  "stateChange": [
    {
      "state": "done.ready",
      "changeReason": "POQ processing completed",
      "changeDate": "2026-11-26T14:56:30.108528Z"
    }
  ]
}
```

</details>

<a id="carrier-ethernet-quote"></a>

### Connect-Ethernet quote

Save this as `ce-quote-request.json`, replacing `<ADDRESS_ID>`, `<ENNI_ID>` and
`<CE_POQ_ID>`. Take the actual offering ids from the POQ response; this template shows
the 100 Mbps offering. Configuration URNs now end in `:quote`, and the item
relationship is `quoteItemRelationship`.

```json
{
  "externalId": "buyer-demo-ce-quote-001",
  "buyerRequestedQuoteLevel": "firm",
  "instantSyncQuote": true,
  "quoteItem": [
    {
      "id": "quote-uni",
      "action": "add",
      "productOfferingQualificationItem": {
        "id": "poq-uni",
        "productOfferingQualificationId": "<CE_POQ_ID>"
      },
      "requestedQuoteItemTerm": {
        "duration": {
          "amount": 12,
          "units": "calendarMonths"
        }
      },
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-UNI"
        },
        "place": [
          {
            "id": "<ADDRESS_ID>",
            "@type": "GeographicSiteRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:sonata:carrier-ethernet-operator-uni:v2.0.0:quote",
          "listofPhysicalLinks": [
            {
              "id": "LC__1000BASE_LX",
              "uniConnectorType": "LC",
              "physicalLink": "1000BASE_LX"
            }
          ]
        }
      }
    },
    {
      "id": "quote-eline",
      "action": "add",
      "productOfferingQualificationItem": {
        "id": "poq-eline",
        "productOfferingQualificationId": "<CE_POQ_ID>"
      },
      "quoteItemRelationship": [
        {
          "id": "quote-uni",
          "relationshipType": "UNI_REFERENCE"
        }
      ],
      "requestedQuoteItemTerm": {
        "duration": {
          "amount": 12,
          "units": "calendarMonths"
        }
      },
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-100"
        },
        "productRelationship": [
          {
            "id": "<ENNI_ID>",
            "relationshipType": "ENNI_REFERENCE"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:sonata:access-eline:v2.0.0:quote",
          "listOfClassOfServiceNames": [
            "Basic"
          ],
          "uniEp": {
            "ovcEndPointMap": {
              "mapType": "FORM_U",
              "ovcEndPointMapFormU": [
                200
              ]
            },
            "ingressBandwidthProfilePerClassOfServiceName": [
              {
                "classOfServiceName": "Basic",
                "bwpFlow": {
                  "cir": {
                    "irValue": 100,
                    "irUnits": "MBPS"
                  },
                  "envelopeId": "1234567890"
                }
              }
            ]
          },
          "enniEp": {
            "ovcEndPointMap": {
              "mapType": "FORM_E",
              "ovcEndPointMapFormE": [
                100
              ]
            },
            "ingressBandwidthProfilePerClassOfServiceName": [
              {
                "classOfServiceName": "Basic",
                "bwpFlow": {
                  "cir": {
                    "irValue": 100,
                    "irUnits": "MBPS"
                  },
                  "envelopeId": "1234567890"
                }
              }
            ]
          }
        }
      }
    }
  ]
}
```

```bash
curl -sS -X POST "$BASE/quote" \
  -H "x-api-key: $KEY" -H "Content-Type: application/json" \
  --data-binary @ce-quote-request.json
```

Use the top-level `id` as `<CE_QUOTE_ID>`, and keep the item ids `quote-uni` and
`quote-eline`. Each item references its own POQ item, while both reference the same
POQ resource. The E-Line's `UNI_REFERENCE` points to the UNI item `quote-uni` within
this quote. Review the E-Line's price and term; the UNI's `quoteItemPrice: []` means
no separate charge is quoted for the port.

<details>
<summary>Example response, retrieved with <code>GET /quote/{id}</code> after the order below was placed: the POST answered <code>approved.orderable</code> with the first <code>stateChange</code> entry only</summary>

```json
{
  "id": "<CE_QUOTE_ID>",
  "href": "https://<host>/<stage>/billie/quote/<CE_QUOTE_ID>",
  "externalId": "buyer-demo-ce-quote-001",
  "state": "accepted",
  "quoteLevel": "firm",
  "buyerRequestedQuoteLevel": "firm",
  "instantSyncQuote": true,
  "effectiveQuoteCompletionDate": "2026-11-26T14:56:30.828588Z",
  "expectedQuoteCompletionDate": "2026-11-26T14:58:30.828588Z",
  "quoteDate": "2026-11-26T14:56:30.828588Z",
  "validFor": {
    "startDateTime": "2026-11-26T14:56:30.828588Z",
    "endDateTime": "2027-02-24T14:56:30.828588Z"
  },
  "relatedContactInformation": [
    {
      "role": "sellerContactInformation",
      "name": "Cegecom Sales",
      "organization": "Cegecom",
      "number": "+352264991",
      "emailAddress": "sales@cegecom.lu",
      "postalAddress": {
        "@type": "FieldedAddress",
        "role": "postalAddress",
        "streetName": "Rue Jean Piret",
        "streetNr": "3",
        "postcode": "2350",
        "locality": "Gasperich",
        "city": "Luxembourg",
        "country": "Luxembourg"
      }
    }
  ],
  "note": [],
  "quoteItem": [
    {
      "id": "quote-uni",
      "action": "add",
      "state": "approved.orderable",
      "productOfferingQualificationItem": {
        "id": "poq-uni",
        "productOfferingQualificationId": "<CE_POQ_ID>"
      },
      "quoteItemRelationship": [],
      "subjectToFeasibilityCheck": false,
      "quoteItemInstallationInterval": {
        "amount": 40,
        "units": "businessDays"
      },
      "requestedQuoteItemTerm": {
        "duration": {
          "amount": 12,
          "units": "calendarMonths"
        }
      },
      "quoteItemTerm": [
        {
          "duration": {
            "amount": 12,
            "units": "calendarMonths"
          },
          "rollInterval": {
            "amount": 1,
            "units": "calendarMonths"
          }
        }
      ],
      "quoteItemPrice": [],
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-UNI"
        },
        "place": [
          {
            "id": "<ADDRESS_ID>",
            "@type": "GeographicSiteRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productRelationship": [],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:sonata:carrier-ethernet-operator-uni:v2.0.0:quote",
          "listofPhysicalLinks": [
            {
              "id": "LC__1000BASE_LX",
              "uniConnectorType": "LC",
              "physicalLink": "1000BASE_LX"
            }
          ]
        }
      },
      "relatedContactInformation": [],
      "note": [],
      "terminationError": []
    },
    {
      "id": "quote-eline",
      "action": "add",
      "state": "approved.orderable",
      "productOfferingQualificationItem": {
        "id": "poq-eline",
        "productOfferingQualificationId": "<CE_POQ_ID>"
      },
      "quoteItemRelationship": [
        {
          "id": "quote-uni",
          "relationshipType": "UNI_REFERENCE"
        }
      ],
      "subjectToFeasibilityCheck": false,
      "quoteItemInstallationInterval": {
        "amount": 40,
        "units": "businessDays"
      },
      "requestedQuoteItemTerm": {
        "duration": {
          "amount": 12,
          "units": "calendarMonths"
        }
      },
      "quoteItemTerm": [
        {
          "duration": {
            "amount": 12,
            "units": "calendarMonths"
          },
          "rollInterval": {
            "amount": 1,
            "units": "calendarMonths"
          }
        }
      ],
      "quoteItemPrice": [
        {
          "name": "Installation Fee",
          "description": "One-time installation and setup fee",
          "priceType": "nonRecurring",
          "price": {
            "dutyFreeAmount": {
              "value": 100.0,
              "unit": "EUR"
            }
          }
        },
        {
          "name": "Monthly Service Fee",
          "description": "100 Mbps service monthly fee",
          "priceType": "recurring",
          "recurringChargePeriod": "month",
          "price": {
            "dutyFreeAmount": {
              "value": 50.0,
              "unit": "EUR"
            }
          }
        }
      ],
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-100"
        },
        "productRelationship": [
          {
            "id": "<ENNI_ID>",
            "relationshipType": "ENNI_REFERENCE"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:sonata:access-eline:v2.0.0:quote",
          "listOfClassOfServiceNames": [
            "Basic"
          ],
          "uniEp": {
            "ovcEndPointMap": {
              "mapType": "FORM_U",
              "ovcEndPointMapFormU": [
                200
              ]
            },
            "ingressBandwidthProfilePerClassOfServiceName": [
              {
                "classOfServiceName": "Basic",
                "bwpFlow": {
                  "cir": {
                    "irValue": 100,
                    "irUnits": "MBPS"
                  },
                  "envelopeId": "1234567890"
                }
              }
            ]
          },
          "enniEp": {
            "ovcEndPointMap": {
              "mapType": "FORM_E",
              "ovcEndPointMapFormE": [
                100
              ]
            },
            "ingressBandwidthProfilePerClassOfServiceName": [
              {
                "classOfServiceName": "Basic",
                "bwpFlow": {
                  "cir": {
                    "irValue": 100,
                    "irUnits": "MBPS"
                  },
                  "envelopeId": "1234567890"
                }
              }
            ]
          }
        }
      },
      "relatedContactInformation": [],
      "note": [],
      "terminationError": []
    }
  ],
  "stateChange": [
    {
      "state": "approved.orderable",
      "changeDate": "2026-11-26T14:56:30.828588Z",
      "changeReason": "Quote processing completed successfully."
    },
    {
      "state": "accepted",
      "changeDate": "2026-11-26T14:56:31.408696Z",
      "changeReason": "Product Order placed against this quote"
    }
  ]
}
```

</details>

<a id="carrier-ethernet-order"></a>

### Connect-Ethernet order

**Submitting this request places an order.** Save this as `ce-order-request.json`,
replacing `<ADDRESS_ID>`, `<ENNI_ID>` and `<CE_QUOTE_ID>`. Use the offering ids the
quote returned:

```json
{
  "externalId": "buyer-demo-ce-order-001",
  "relatedContactInformation": [
    {
      "role": "productOrderContact",
      "name": "Integration Contact",
      "emailAddress": "integration@example.com",
      "number": "+352123456789"
    }
  ],
  "productOrderItem": [
    {
      "id": "order-uni",
      "action": "add",
      "quoteItem": {
        "id": "quote-uni",
        "quoteId": "<CE_QUOTE_ID>"
      },
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-UNI"
        },
        "place": [
          {
            "id": "<ADDRESS_ID>",
            "@type": "GeographicSiteRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:sonata:carrier-ethernet-operator-uni:v2.0.0:order",
          "listofPhysicalLinks": [
            {
              "id": "LC__1000BASE_LX",
              "uniConnectorType": "LC",
              "physicalLink": "1000BASE_LX"
            }
          ]
        }
      }
    },
    {
      "id": "order-eline",
      "action": "add",
      "quoteItem": {
        "id": "quote-eline",
        "quoteId": "<CE_QUOTE_ID>"
      },
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-100"
        },
        "productRelationship": [
          {
            "id": "<ENNI_ID>",
            "relationshipType": "ENNI_REFERENCE"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:sonata:access-eline:v2.0.0:order",
          "listOfClassOfServiceNames": [
            "Basic"
          ],
          "uniEp": {
            "ovcEndPointMap": {
              "mapType": "FORM_U",
              "ovcEndPointMapFormU": [
                200
              ]
            },
            "ingressBandwidthProfilePerClassOfServiceName": [
              {
                "classOfServiceName": "Basic",
                "bwpFlow": {
                  "cir": {
                    "irValue": 100,
                    "irUnits": "MBPS"
                  },
                  "envelopeId": "1234567890"
                }
              }
            ]
          },
          "enniEp": {
            "ovcEndPointMap": {
              "mapType": "FORM_E",
              "ovcEndPointMapFormE": [
                100
              ]
            },
            "ingressBandwidthProfilePerClassOfServiceName": [
              {
                "classOfServiceName": "Basic",
                "bwpFlow": {
                  "cir": {
                    "irValue": 100,
                    "irUnits": "MBPS"
                  },
                  "envelopeId": "1234567890"
                }
              }
            ]
          }
        }
      }
    }
  ]
}
```

```bash
curl -sS -X POST "$BASE/productOrder" \
  -H "x-api-key: $KEY" -H "Content-Type: application/json" \
  --data-binary @ce-order-request.json
```

The order includes both items. Its own item ids (`order-uni`, `order-eline`) need not
match the quote's ids: `quoteItem.id` identifies the quote item being ordered. Both
references must use the same quote resource id. Configuration URNs end in `:order`;
send the full configuration from each quoted item, using the corresponding Order
URN. Other configuration values must match the quote: see
[the same product through the flow](#the-same-product-through-the-flow).

<details>
<summary>Example response (<code>201 Created</code>)</summary>

```json
{
  "id": "<CE_ORDER_ID>",
  "href": "https://<host>/<stage>/billie/productOrder/<CE_ORDER_ID>",
  "externalId": "buyer-demo-ce-order-001",
  "state": "acknowledged",
  "orderDate": "2026-11-26T14:56:31.408256+00:00",
  "relatedContactInformation": [
    {
      "role": "productOrderContact",
      "name": "Integration Contact",
      "emailAddress": "integration@example.com",
      "number": "+352123456789"
    },
    {
      "role": "sellerContact",
      "name": "Cegecom Sales",
      "organization": "Cegecom",
      "number": "+352264991",
      "emailAddress": "sales@cegecom.lu",
      "postalAddress": {
        "@type": "FieldedAddress",
        "role": "postalAddress",
        "streetName": "Rue Jean Piret",
        "streetNr": "3",
        "postcode": "2350",
        "locality": "Gasperich",
        "city": "Luxembourg",
        "country": "Luxembourg"
      }
    }
  ],
  "note": [],
  "productOrderItem": [
    {
      "id": "order-uni",
      "action": "add",
      "state": "acknowledged",
      "quoteItem": {
        "id": "quote-uni",
        "quoteId": "<CE_QUOTE_ID>"
      },
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-UNI"
        },
        "place": [
          {
            "id": "<ADDRESS_ID>",
            "@type": "GeographicSiteRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:sonata:carrier-ethernet-operator-uni:v2.0.0:order",
          "listofPhysicalLinks": [
            {
              "id": "LC__1000BASE_LX",
              "uniConnectorType": "LC",
              "physicalLink": "1000BASE_LX"
            }
          ]
        }
      }
    },
    {
      "id": "order-eline",
      "action": "add",
      "state": "acknowledged",
      "quoteItem": {
        "id": "quote-eline",
        "quoteId": "<CE_QUOTE_ID>"
      },
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-100"
        },
        "productRelationship": [
          {
            "id": "<ENNI_ID>",
            "relationshipType": "ENNI_REFERENCE"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:sonata:access-eline:v2.0.0:order",
          "listOfClassOfServiceNames": [
            "Basic"
          ],
          "uniEp": {
            "ovcEndPointMap": {
              "mapType": "FORM_U",
              "ovcEndPointMapFormU": [
                200
              ]
            },
            "ingressBandwidthProfilePerClassOfServiceName": [
              {
                "classOfServiceName": "Basic",
                "bwpFlow": {
                  "cir": {
                    "irValue": 100,
                    "irUnits": "MBPS"
                  },
                  "envelopeId": "1234567890"
                }
              }
            ]
          },
          "enniEp": {
            "ovcEndPointMap": {
              "mapType": "FORM_E",
              "ovcEndPointMapFormE": [
                100
              ]
            },
            "ingressBandwidthProfilePerClassOfServiceName": [
              {
                "classOfServiceName": "Basic",
                "bwpFlow": {
                  "cir": {
                    "irValue": 100,
                    "irUnits": "MBPS"
                  },
                  "envelopeId": "1234567890"
                }
              }
            ]
          }
        }
      }
    }
  ],
  "stateChange": [
    {
      "state": "acknowledged",
      "reason": "Order received",
      "changeDate": "2026-11-26T14:56:31.408256+00:00"
    }
  ]
}
```

</details>

The initial order state is `acknowledged`, and the quote moves to `accepted`.
Retrieve the order by the id returned in its response, or find it by your reference:

```bash
curl -sS -G "$BASE/productOrder" -H "x-api-key: $KEY" \
  --data-urlencode "externalId=buyer-demo-ce-order-001"
```

---

## EPL to a datacenter

**Without an ENNI with us**, you can still buy Connect-Ethernet: as an **EPL**
(Ethernet Private Line, MEF's Subscriber E-Line), a line from your end customer's site
to one of **our datacenters**, where you collect the service.

```
  end customer's site                Cegecom                   our datacenter
  +-----------------+     UNI A     +-----+     UNI Z     +--------------------+
  |  customer kit   |---------------| EPL |---------------|  your kit, or a    |
  +-----------------+               +-----+               |  cross-connect     |
                                                          +--------------------+
```

**Which to use:**

| You have | Buy | Its far end |
|---|---|---|
| an ENNI with us (`GET /enni` lists yours) | the Access E-Line: [Connect-Ethernet integration](#connect-ethernet-integration) | your ENNI |
| no ENNI with us | the EPL, below | one of our datacenters (`GET /geographicSite` lists them) |

Both are the same Connect-Ethernet offerings at the same price: an EPL uses
`CONNECT-ETHERNET-<rate>` for the line and `CONNECT-ETHERNET-UNI` for each port. You
choose the product with `productConfiguration.@type`; we never switch it for you.

An EPL request holds three items, plus one optional item:

| Item | `@type` (POQ shown; use `:quote` and `:order` on those endpoints) | `place` |
|---|---|---|
| **UNI A**, the port at your end customer's site | `urn:mef:lso:spec:cantata-sonata:carrier-ethernet-subscriber-uni:v0.1.0:poq` | a `GeographicAddressRef` with the address id from address validation |
| **UNI Z**, the port at our datacenter | the same Subscriber UNI URN | a `GeographicSiteRef` with the site `id` from [`GET /geographicSite`](#datacenter-sites) |
| **EPL**, the line between them | `urn:mef:lso:spec:cantata-sonata:epl:v0.1.0:poq` | none: it takes UNI A's |
| **Cross-connect** (optional), the patch from UNI Z to your equipment in that datacenter | `CROSS_CONNECT`, with offering `CROSS-CONNECT` | none: it takes UNI Z's |

Note the namespace and version: `cantata-sonata` and `v0.1.0`, as in the MEF Billie
SDK, not the Access E-Line's `sonata` and `v2.0.0`.

**How the items are linked.** Through the item relationships (`qualificationItemRelationship`
on a POQ, `quoteItemRelationship` on a quote):

- the EPL names UNI A with exactly one `CONNECTS_TO_UNI_A`, and UNI Z with exactly one
  `CONNECTS_TO_UNI_Z`;
- the cross-connect names UNI Z with `UNI_REFERENCE`.

The EPL also states `evcEndPoints`: exactly two, one per UNI, each with its rate and
`uni.href`. The MEF schema requires `uni.href`, but we never read it: the relationships
decide which UNI is which end. The schema types it as a URI, so we recommend
`urn:item:` followed by the UNI item's `id` (`urn:item:poq-uni-a`): a schema-checking
tool accepts it, and a reader sees which item is meant. Any non-empty value is accepted.

**Refused at POQ and quote, with `422`:**

| Request | Code | `propertyPath` |
|---|---|---|
| the EPL names no, or two, `CONNECTS_TO_UNI_A` or `CONNECTS_TO_UNI_Z`, or names an item that is not a Subscriber UNI | `missingProperty` / `invalidValue` | the EPL's relationships |
| `evcEndPoints` absent, not two, or an end point with no `uni.href` | `missingProperty` / `invalidValue` | `.../productConfiguration/evcEndPoints` |
| UNI Z's place is not a `GeographicSiteRef` | `invalidValue` | UNI Z's `place/<n>/@type` |
| UNI Z's site is not one of our datacenters | `referenceNotFound` | UNI Z's `place/<n>/id` |
| UNI A and UNI Z are the same site. To connect within one datacenter, ask for a cross-connect | `invalidValue` | the EPL's relationships |
| a cross-connect with no `UNI_REFERENCE`, even with a `place` of its own: it is never sold alone | `missingProperty` | the cross-connect's relationships |
| a cross-connect whose `UNI_REFERENCE` is not an EPL's UNI Z | `invalidValue` | the cross-connect's relationships |
| on a quote: a Subscriber UNI that no EPL names | `invalidValue` | the UNI item |

UNI A may itself be one of our datacenters: a line between two of them is accepted.

The examples use the convention of the
[worked integration example](#worked-integration-example). Besides `<ADDRESS_ID>`,
this flow uses:

| Placeholder | Replace with |
|---|---|
| `<SITE_ID>` | the `id` of the datacenter, from `GET /geographicSite` |
| `<EPL_POQ_ID>` | the top-level `id` of the POQ response |
| `<EPL_QUOTE_ID>` | the top-level `id` of the quote response |
| `<EPL_ORDER_ID>` | the top-level `id` of the order response |

This 300 Mbps POQ, with a cross-connect, is a complete request template:

```json
{
  "externalId": "buyer-demo-epl-poq-001",
  "instantSyncQualification": true,
  "provideAlternative": false,
  "relatedContactInformation": [
    {
      "role": "buyerContactInformation",
      "name": "Integration Contact",
      "number": "+352123456789",
      "emailAddress": "integration@example.com"
    }
  ],
  "productOfferingQualificationItem": [
    {
      "id": "poq-uni-a",
      "action": "add",
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-UNI"
        },
        "place": [
          {
            "id": "<ADDRESS_ID>",
            "@type": "GeographicAddressRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:cantata-sonata:carrier-ethernet-subscriber-uni:v0.1.0:poq"
        }
      }
    },
    {
      "id": "poq-uni-z",
      "action": "add",
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-UNI"
        },
        "place": [
          {
            "id": "<SITE_ID>",
            "@type": "GeographicSiteRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:cantata-sonata:carrier-ethernet-subscriber-uni:v0.1.0:poq"
        }
      }
    },
    {
      "id": "poq-epl",
      "action": "add",
      "qualificationItemRelationship": [
        {
          "id": "poq-uni-a",
          "relationshipType": "CONNECTS_TO_UNI_A"
        },
        {
          "id": "poq-uni-z",
          "relationshipType": "CONNECTS_TO_UNI_Z"
        }
      ],
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-300"
        },
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:cantata-sonata:epl:v0.1.0:poq",
          "evcEndPoints": [
            {
              "uni": {
                "href": "urn:item:poq-uni-a"
              },
              "ingressBandwidthProfilePerClassofServiceName": [
                {
                  "classOfServiceName": "Basic",
                  "bwpFlow": {
                    "cir": {
                      "irValue": 300,
                      "irUnits": "MBPS"
                    }
                  }
                }
              ]
            },
            {
              "uni": {
                "href": "urn:item:poq-uni-z"
              },
              "ingressBandwidthProfilePerClassofServiceName": [
                {
                  "classOfServiceName": "Basic",
                  "bwpFlow": {
                    "cir": {
                      "irValue": 300,
                      "irUnits": "MBPS"
                    }
                  }
                }
              ]
            }
          ]
        }
      }
    },
    {
      "id": "poq-xc",
      "action": "add",
      "qualificationItemRelationship": [
        {
          "id": "poq-uni-z",
          "relationshipType": "UNI_REFERENCE"
        }
      ],
      "product": {
        "productOffering": {
          "id": "CROSS-CONNECT"
        },
        "productConfiguration": {
          "@type": "CROSS_CONNECT"
        }
      }
    }
  ]
}
```

`ingressBandwidthProfilePerClassofServiceName` is spelt with a lower-case `of`, as in
the MEF EPL schema (the Access E-Line's is `...PerClassOfServiceName`). The EPL schema
types it as one object while its description says a list; both are accepted, an
object read as a list of one.

**What the POQ answers, per item:**

| Item | Answer |
|---|---|
| UNI A | the usual fibre check at the address, as for an Access E-Line |
| UNI Z | `green`, `On-Net`: we are in the datacenter |
| EPL | the worse of its two UNIs' answers. A red address makes the EPL red with the usual reason |
| cross-connect | its UNI Z's answer |

Every green or yellow item states the installation interval (40 working days); a red
one states none.

<details>
<summary>Example response (<code>201 Created</code>): every item green. Use its top-level <code>id</code> as <code>&lt;EPL_POQ_ID&gt;</code></summary>

```json
{
  "id": "<EPL_POQ_ID>",
  "href": "https://<host>/<stage>/billie/productOfferingQualification/<EPL_POQ_ID>",
  "externalId": "buyer-demo-epl-poq-001",
  "state": "done.ready",
  "instantSyncQualification": true,
  "provideAlternative": false,
  "effectiveQualificationDate": "2026-12-18T13:02:35.700236Z",
  "expectedPOQCompletionDate": "2026-12-18T13:02:35.700236Z",
  "relatedContactInformation": [
    {
      "role": "buyerContactInformation",
      "name": "Integration Contact",
      "number": "+352123456789",
      "emailAddress": "integration@example.com"
    },
    {
      "role": "sellerContactInformation",
      "name": "Cegecom Sales",
      "organization": "Cegecom",
      "number": "+352264991",
      "emailAddress": "sales@cegecom.lu",
      "postalAddress": {
        "@type": "FieldedAddress",
        "role": "postalAddress",
        "streetName": "Rue Jean Piret",
        "streetNr": "3",
        "postcode": "2350",
        "locality": "Gasperich",
        "city": "Luxembourg",
        "country": "Luxembourg"
      }
    }
  ],
  "productOfferingQualificationItem": [
    {
      "id": "poq-uni-a",
      "action": "add",
      "state": "done.ready",
      "serviceabilityConfidence": "green",
      "serviceabilityConfidenceReason": "Fiber available",
      "subjectToFeasibilityCheck": false,
      "alternateProductOfferingProposal": [],
      "installationInterval": {
        "amount": 40,
        "units": "businessDays"
      },
      "guaranteedUntilDate": "2027-12-18T13:02:35.700185Z",
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-UNI"
        },
        "place": [
          {
            "id": "<ADDRESS_ID>",
            "@type": "GeographicAddressRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:cantata-sonata:carrier-ethernet-subscriber-uni:v0.1.0:poq"
        }
      },
      "terminationError": [],
      "stateChange": [
        {
          "state": "done.ready",
          "changeReason": "POQ item processing completed.",
          "changeDate": "2026-12-18T13:02:35.700068+00:00"
        }
      ]
    },
    {
      "id": "poq-uni-z",
      "action": "add",
      "state": "done.ready",
      "serviceabilityConfidence": "green",
      "serviceabilityConfidenceReason": "On-Net",
      "subjectToFeasibilityCheck": false,
      "alternateProductOfferingProposal": [],
      "installationInterval": {
        "amount": 40,
        "units": "businessDays"
      },
      "guaranteedUntilDate": "2027-12-18T13:02:35.700207Z",
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-UNI"
        },
        "place": [
          {
            "id": "<SITE_ID>",
            "@type": "GeographicSiteRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:cantata-sonata:carrier-ethernet-subscriber-uni:v0.1.0:poq"
        }
      },
      "terminationError": [],
      "stateChange": [
        {
          "state": "done.ready",
          "changeReason": "POQ item processing completed.",
          "changeDate": "2026-12-18T13:02:35.700068+00:00"
        }
      ]
    },
    {
      "id": "poq-epl",
      "action": "add",
      "state": "done.ready",
      "qualificationItemRelationship": [
        {
          "id": "poq-uni-a",
          "relationshipType": "CONNECTS_TO_UNI_A"
        },
        {
          "id": "poq-uni-z",
          "relationshipType": "CONNECTS_TO_UNI_Z"
        }
      ],
      "serviceabilityConfidence": "green",
      "serviceabilityConfidenceReason": "Fiber available",
      "subjectToFeasibilityCheck": false,
      "alternateProductOfferingProposal": [],
      "installationInterval": {
        "amount": 40,
        "units": "businessDays"
      },
      "guaranteedUntilDate": "2027-12-18T13:02:35.700227Z",
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-300"
        },
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:cantata-sonata:epl:v0.1.0:poq",
          "evcEndPoints": [
            {
              "uni": {
                "href": "urn:item:poq-uni-a"
              },
              "ingressBandwidthProfilePerClassofServiceName": [
                {
                  "classOfServiceName": "Basic",
                  "bwpFlow": {
                    "cir": {
                      "irValue": 300,
                      "irUnits": "MBPS"
                    }
                  }
                }
              ]
            },
            {
              "uni": {
                "href": "urn:item:poq-uni-z"
              },
              "ingressBandwidthProfilePerClassofServiceName": [
                {
                  "classOfServiceName": "Basic",
                  "bwpFlow": {
                    "cir": {
                      "irValue": 300,
                      "irUnits": "MBPS"
                    }
                  }
                }
              ]
            }
          ]
        }
      },
      "terminationError": [],
      "stateChange": [
        {
          "state": "done.ready",
          "changeReason": "POQ item processing completed.",
          "changeDate": "2026-12-18T13:02:35.700068+00:00"
        }
      ]
    },
    {
      "id": "poq-xc",
      "action": "add",
      "state": "done.ready",
      "qualificationItemRelationship": [
        {
          "id": "poq-uni-z",
          "relationshipType": "UNI_REFERENCE"
        }
      ],
      "serviceabilityConfidence": "green",
      "serviceabilityConfidenceReason": "On-Net",
      "subjectToFeasibilityCheck": false,
      "alternateProductOfferingProposal": [],
      "installationInterval": {
        "amount": 40,
        "units": "businessDays"
      },
      "guaranteedUntilDate": "2027-12-18T13:02:35.700233Z",
      "product": {
        "productOffering": {
          "id": "CROSS-CONNECT"
        },
        "productConfiguration": {
          "@type": "CROSS_CONNECT"
        }
      },
      "terminationError": [],
      "stateChange": [
        {
          "state": "done.ready",
          "changeReason": "POQ item processing completed.",
          "changeDate": "2026-12-18T13:02:35.700068+00:00"
        }
      ]
    }
  ],
  "stateChange": [
    {
      "state": "done.ready",
      "changeReason": "POQ processing completed",
      "changeDate": "2026-12-18T13:02:35.700236Z"
    }
  ]
}
```

</details>

### EPL quote

Save this as `epl-quote-request.json`, replacing `<ADDRESS_ID>`, `<SITE_ID>` and
`<EPL_POQ_ID>`. Each item names the POQ item it was qualified in. Configuration URNs
now end in `:quote`, and the item relationship is `quoteItemRelationship`:

```json
{
  "externalId": "buyer-demo-epl-quote-001",
  "buyerRequestedQuoteLevel": "firm",
  "instantSyncQuote": true,
  "quoteItem": [
    {
      "id": "quote-uni-a",
      "action": "add",
      "productOfferingQualificationItem": {
        "id": "poq-uni-a",
        "productOfferingQualificationId": "<EPL_POQ_ID>"
      },
      "requestedQuoteItemTerm": {
        "duration": {
          "amount": 12,
          "units": "calendarMonths"
        }
      },
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-UNI"
        },
        "place": [
          {
            "id": "<ADDRESS_ID>",
            "@type": "GeographicAddressRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:cantata-sonata:carrier-ethernet-subscriber-uni:v0.1.0:quote"
        }
      }
    },
    {
      "id": "quote-uni-z",
      "action": "add",
      "productOfferingQualificationItem": {
        "id": "poq-uni-z",
        "productOfferingQualificationId": "<EPL_POQ_ID>"
      },
      "requestedQuoteItemTerm": {
        "duration": {
          "amount": 12,
          "units": "calendarMonths"
        }
      },
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-UNI"
        },
        "place": [
          {
            "id": "<SITE_ID>",
            "@type": "GeographicSiteRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:cantata-sonata:carrier-ethernet-subscriber-uni:v0.1.0:quote"
        }
      }
    },
    {
      "id": "quote-epl",
      "action": "add",
      "productOfferingQualificationItem": {
        "id": "poq-epl",
        "productOfferingQualificationId": "<EPL_POQ_ID>"
      },
      "quoteItemRelationship": [
        {
          "id": "quote-uni-a",
          "relationshipType": "CONNECTS_TO_UNI_A"
        },
        {
          "id": "quote-uni-z",
          "relationshipType": "CONNECTS_TO_UNI_Z"
        }
      ],
      "requestedQuoteItemTerm": {
        "duration": {
          "amount": 12,
          "units": "calendarMonths"
        }
      },
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-300"
        },
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:cantata-sonata:epl:v0.1.0:quote",
          "evcEndPoints": [
            {
              "uni": {
                "href": "urn:item:quote-uni-a"
              },
              "ingressBandwidthProfilePerClassofServiceName": [
                {
                  "classOfServiceName": "Basic",
                  "bwpFlow": {
                    "cir": {
                      "irValue": 300,
                      "irUnits": "MBPS"
                    }
                  }
                }
              ]
            },
            {
              "uni": {
                "href": "urn:item:quote-uni-z"
              },
              "ingressBandwidthProfilePerClassofServiceName": [
                {
                  "classOfServiceName": "Basic",
                  "bwpFlow": {
                    "cir": {
                      "irValue": 300,
                      "irUnits": "MBPS"
                    }
                  }
                }
              ]
            }
          ]
        }
      }
    },
    {
      "id": "quote-xc",
      "action": "add",
      "productOfferingQualificationItem": {
        "id": "poq-xc",
        "productOfferingQualificationId": "<EPL_POQ_ID>"
      },
      "quoteItemRelationship": [
        {
          "id": "quote-uni-z",
          "relationshipType": "UNI_REFERENCE"
        }
      ],
      "requestedQuoteItemTerm": {
        "duration": {
          "amount": 12,
          "units": "calendarMonths"
        }
      },
      "product": {
        "productOffering": {
          "id": "CROSS-CONNECT"
        },
        "productConfiguration": {
          "@type": "CROSS_CONNECT"
        }
      }
    }
  ]
}
```

**How it is priced:**

- **The EPL** carries the line's price, exactly as an Access E-Line at the same
  offering and term, discounts included. If UNI A is in one of our datacenters, your
  price list's datacenter price applies, as for an Access E-Line. The datacenter at
  UNI Z never changes the price.
- **The two UNIs** are not charged.
- **The cross-connect** has its own price on your price list, which can differ by
  datacenter. If it is not available at that datacenter on your price list, the quote
  is refused with `422 referenceNotFound` on its `productOffering/id`. Quote the EPL
  without it, or contact us.

The cross-connect is optional: leave the item out to make your own arrangements in the
datacenter. A budgetary quote needs no POQ, as for every product. The quote states are
the usual ones: see [Quote states](#quote-states).

The quote checks the same request shape as the POQ, so a quote never accepts what
the POQ refused. Each item must match the POQ item it names, its datacenter included.

<details>
<summary>Example response (<code>201 Created</code>): prices are illustrative. Use its top-level <code>id</code> as <code>&lt;EPL_QUOTE_ID&gt;</code></summary>

```json
{
  "id": "<EPL_QUOTE_ID>",
  "href": "https://<host>/<stage>/billie/quote/<EPL_QUOTE_ID>",
  "externalId": "buyer-demo-epl-quote-001",
  "state": "approved.orderable",
  "quoteLevel": "firm",
  "buyerRequestedQuoteLevel": "firm",
  "instantSyncQuote": true,
  "effectiveQuoteCompletionDate": "2026-12-18T13:02:35.702024Z",
  "expectedQuoteCompletionDate": "2026-12-18T13:04:35.702024Z",
  "quoteDate": "2026-12-18T13:02:35.702024Z",
  "validFor": {
    "startDateTime": "2026-12-18T13:02:35.702024Z",
    "endDateTime": "2027-03-18T13:02:35.702024Z"
  },
  "relatedContactInformation": [
    {
      "role": "sellerContactInformation",
      "name": "Cegecom Sales",
      "organization": "Cegecom",
      "number": "+352264991",
      "emailAddress": "sales@cegecom.lu",
      "postalAddress": {
        "@type": "FieldedAddress",
        "role": "postalAddress",
        "streetName": "Rue Jean Piret",
        "streetNr": "3",
        "postcode": "2350",
        "locality": "Gasperich",
        "city": "Luxembourg",
        "country": "Luxembourg"
      }
    }
  ],
  "note": [],
  "quoteItem": [
    {
      "id": "quote-uni-a",
      "action": "add",
      "state": "approved.orderable",
      "productOfferingQualificationItem": {
        "id": "poq-uni-a",
        "productOfferingQualificationId": "<EPL_POQ_ID>"
      },
      "quoteItemRelationship": [],
      "subjectToFeasibilityCheck": false,
      "quoteItemInstallationInterval": {
        "amount": 40,
        "units": "businessDays"
      },
      "requestedQuoteItemTerm": {
        "duration": {
          "amount": 12,
          "units": "calendarMonths"
        }
      },
      "quoteItemTerm": [
        {
          "duration": {
            "amount": 12,
            "units": "calendarMonths"
          },
          "rollInterval": {
            "amount": 1,
            "units": "calendarMonths"
          }
        }
      ],
      "quoteItemPrice": [],
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-UNI"
        },
        "place": [
          {
            "id": "<ADDRESS_ID>",
            "@type": "GeographicAddressRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productRelationship": [],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:cantata-sonata:carrier-ethernet-subscriber-uni:v0.1.0:quote"
        }
      },
      "relatedContactInformation": [],
      "note": [],
      "terminationError": []
    },
    {
      "id": "quote-uni-z",
      "action": "add",
      "state": "approved.orderable",
      "productOfferingQualificationItem": {
        "id": "poq-uni-z",
        "productOfferingQualificationId": "<EPL_POQ_ID>"
      },
      "quoteItemRelationship": [],
      "subjectToFeasibilityCheck": false,
      "quoteItemInstallationInterval": {
        "amount": 40,
        "units": "businessDays"
      },
      "requestedQuoteItemTerm": {
        "duration": {
          "amount": 12,
          "units": "calendarMonths"
        }
      },
      "quoteItemTerm": [
        {
          "duration": {
            "amount": 12,
            "units": "calendarMonths"
          },
          "rollInterval": {
            "amount": 1,
            "units": "calendarMonths"
          }
        }
      ],
      "quoteItemPrice": [],
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-UNI"
        },
        "place": [
          {
            "id": "<SITE_ID>",
            "@type": "GeographicSiteRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productRelationship": [],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:cantata-sonata:carrier-ethernet-subscriber-uni:v0.1.0:quote"
        }
      },
      "relatedContactInformation": [],
      "note": [],
      "terminationError": []
    },
    {
      "id": "quote-epl",
      "action": "add",
      "state": "approved.orderable",
      "productOfferingQualificationItem": {
        "id": "poq-epl",
        "productOfferingQualificationId": "<EPL_POQ_ID>"
      },
      "quoteItemRelationship": [
        {
          "id": "quote-uni-a",
          "relationshipType": "CONNECTS_TO_UNI_A"
        },
        {
          "id": "quote-uni-z",
          "relationshipType": "CONNECTS_TO_UNI_Z"
        }
      ],
      "subjectToFeasibilityCheck": false,
      "quoteItemInstallationInterval": {
        "amount": 40,
        "units": "businessDays"
      },
      "requestedQuoteItemTerm": {
        "duration": {
          "amount": 12,
          "units": "calendarMonths"
        }
      },
      "quoteItemTerm": [
        {
          "duration": {
            "amount": 12,
            "units": "calendarMonths"
          },
          "rollInterval": {
            "amount": 1,
            "units": "calendarMonths"
          }
        }
      ],
      "quoteItemPrice": [
        {
          "name": "Installation Fee",
          "description": "One-time installation and setup fee",
          "priceType": "nonRecurring",
          "price": {
            "dutyFreeAmount": {
              "value": 50.0,
              "unit": "EUR"
            }
          }
        },
        {
          "name": "Monthly Service Fee",
          "description": "300 Mbps service monthly fee",
          "priceType": "recurring",
          "recurringChargePeriod": "month",
          "price": {
            "dutyFreeAmount": {
              "value": 100.0,
              "unit": "EUR"
            }
          }
        }
      ],
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-300"
        },
        "productRelationship": [],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:cantata-sonata:epl:v0.1.0:quote",
          "evcEndPoints": [
            {
              "uni": {
                "href": "urn:item:quote-uni-a"
              },
              "ingressBandwidthProfilePerClassofServiceName": [
                {
                  "classOfServiceName": "Basic",
                  "bwpFlow": {
                    "cir": {
                      "irValue": 300,
                      "irUnits": "MBPS"
                    }
                  }
                }
              ]
            },
            {
              "uni": {
                "href": "urn:item:quote-uni-z"
              },
              "ingressBandwidthProfilePerClassofServiceName": [
                {
                  "classOfServiceName": "Basic",
                  "bwpFlow": {
                    "cir": {
                      "irValue": 300,
                      "irUnits": "MBPS"
                    }
                  }
                }
              ]
            }
          ]
        }
      },
      "relatedContactInformation": [],
      "note": [],
      "terminationError": []
    },
    {
      "id": "quote-xc",
      "action": "add",
      "state": "approved.orderable",
      "productOfferingQualificationItem": {
        "id": "poq-xc",
        "productOfferingQualificationId": "<EPL_POQ_ID>"
      },
      "quoteItemRelationship": [
        {
          "id": "quote-uni-z",
          "relationshipType": "UNI_REFERENCE"
        }
      ],
      "subjectToFeasibilityCheck": false,
      "quoteItemInstallationInterval": {
        "amount": 40,
        "units": "businessDays"
      },
      "requestedQuoteItemTerm": {
        "duration": {
          "amount": 12,
          "units": "calendarMonths"
        }
      },
      "quoteItemTerm": [
        {
          "duration": {
            "amount": 12,
            "units": "calendarMonths"
          },
          "rollInterval": {
            "amount": 1,
            "units": "calendarMonths"
          }
        }
      ],
      "quoteItemPrice": [
        {
          "name": "Installation Fee",
          "description": "One-time installation and setup fee",
          "priceType": "nonRecurring",
          "price": {
            "dutyFreeAmount": {
              "value": 30.0,
              "unit": "EUR"
            }
          }
        },
        {
          "name": "Monthly Service Fee",
          "description": "Recurring monthly service fee",
          "priceType": "recurring",
          "recurringChargePeriod": "month",
          "price": {
            "dutyFreeAmount": {
              "value": 20.0,
              "unit": "EUR"
            }
          }
        }
      ],
      "product": {
        "productOffering": {
          "id": "CROSS-CONNECT"
        },
        "productRelationship": [],
        "productConfiguration": {
          "@type": "CROSS_CONNECT"
        }
      },
      "relatedContactInformation": [],
      "note": [],
      "terminationError": []
    }
  ],
  "stateChange": [
    {
      "state": "approved.orderable",
      "changeDate": "2026-12-18T13:02:35.702024Z",
      "changeReason": "Quote processing completed successfully."
    }
  ]
}
```

</details>

### EPL order

**Submitting this request places an order.** Save this as `epl-order-request.json`,
replacing `<ADDRESS_ID>`, `<SITE_ID>` and `<EPL_QUOTE_ID>`. Each item names the quote
item it orders, and restates its product with URNs ending in `:order`:

```json
{
  "externalId": "buyer-demo-epl-order-001",
  "relatedContactInformation": [
    {
      "role": "productOrderContact",
      "name": "Integration Contact",
      "emailAddress": "integration@example.com",
      "number": "+352123456789"
    }
  ],
  "productOrderItem": [
    {
      "id": "order-uni-a",
      "action": "add",
      "quoteItem": {
        "id": "quote-uni-a",
        "quoteId": "<EPL_QUOTE_ID>"
      },
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-UNI"
        },
        "place": [
          {
            "id": "<ADDRESS_ID>",
            "@type": "GeographicAddressRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:cantata-sonata:carrier-ethernet-subscriber-uni:v0.1.0:order"
        }
      }
    },
    {
      "id": "order-uni-z",
      "action": "add",
      "quoteItem": {
        "id": "quote-uni-z",
        "quoteId": "<EPL_QUOTE_ID>"
      },
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-UNI"
        },
        "place": [
          {
            "id": "<SITE_ID>",
            "@type": "GeographicSiteRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:cantata-sonata:carrier-ethernet-subscriber-uni:v0.1.0:order"
        }
      }
    },
    {
      "id": "order-epl",
      "action": "add",
      "quoteItem": {
        "id": "quote-epl",
        "quoteId": "<EPL_QUOTE_ID>"
      },
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-300"
        },
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:cantata-sonata:epl:v0.1.0:order",
          "evcEndPoints": [
            {
              "uni": {
                "href": "urn:item:quote-uni-a"
              },
              "ingressBandwidthProfilePerClassofServiceName": [
                {
                  "classOfServiceName": "Basic",
                  "bwpFlow": {
                    "cir": {
                      "irValue": 300,
                      "irUnits": "MBPS"
                    }
                  }
                }
              ]
            },
            {
              "uni": {
                "href": "urn:item:quote-uni-z"
              },
              "ingressBandwidthProfilePerClassofServiceName": [
                {
                  "classOfServiceName": "Basic",
                  "bwpFlow": {
                    "cir": {
                      "irValue": 300,
                      "irUnits": "MBPS"
                    }
                  }
                }
              ]
            }
          ]
        }
      }
    },
    {
      "id": "order-xc",
      "action": "add",
      "quoteItem": {
        "id": "quote-xc",
        "quoteId": "<EPL_QUOTE_ID>"
      },
      "product": {
        "productOffering": {
          "id": "CROSS-CONNECT"
        },
        "productConfiguration": {
          "@type": "CROSS_CONNECT"
        }
      }
    }
  ]
}
```

An order may take part of a quote, but never part of a line. Refused with
`422 invalidValue` on the item's `quoteItem/id`:

- an EPL without both its UNIs;
- a Subscriber UNI without its EPL;
- a cross-connect without its EPL.

Otherwise an EPL order follows exactly the rules of an Access E-Line order. It starts
`acknowledged`, and the quote moves to `accepted`.

<details>
<summary>Example response (<code>201 Created</code>)</summary>

```json
{
  "id": "<EPL_ORDER_ID>",
  "href": "https://<host>/<stage>/billie/productOrder/<EPL_ORDER_ID>",
  "externalId": "buyer-demo-epl-order-001",
  "state": "acknowledged",
  "orderDate": "2026-12-18T13:02:35.703527+00:00",
  "relatedContactInformation": [
    {
      "role": "productOrderContact",
      "name": "Integration Contact",
      "emailAddress": "integration@example.com",
      "number": "+352123456789"
    },
    {
      "role": "sellerContact",
      "name": "Cegecom Sales",
      "organization": "Cegecom",
      "number": "+352264991",
      "emailAddress": "sales@cegecom.lu",
      "postalAddress": {
        "@type": "FieldedAddress",
        "role": "postalAddress",
        "streetName": "Rue Jean Piret",
        "streetNr": "3",
        "postcode": "2350",
        "locality": "Gasperich",
        "city": "Luxembourg",
        "country": "Luxembourg"
      }
    }
  ],
  "note": [],
  "productOrderItem": [
    {
      "id": "order-uni-a",
      "action": "add",
      "state": "acknowledged",
      "quoteItem": {
        "id": "quote-uni-a",
        "quoteId": "<EPL_QUOTE_ID>"
      },
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-UNI"
        },
        "place": [
          {
            "id": "<ADDRESS_ID>",
            "@type": "GeographicAddressRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:cantata-sonata:carrier-ethernet-subscriber-uni:v0.1.0:order"
        }
      }
    },
    {
      "id": "order-uni-z",
      "action": "add",
      "state": "acknowledged",
      "quoteItem": {
        "id": "quote-uni-z",
        "quoteId": "<EPL_QUOTE_ID>"
      },
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-UNI"
        },
        "place": [
          {
            "id": "<SITE_ID>",
            "@type": "GeographicSiteRef",
            "role": "INSTALL_LOCATION"
          }
        ],
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:cantata-sonata:carrier-ethernet-subscriber-uni:v0.1.0:order"
        }
      }
    },
    {
      "id": "order-epl",
      "action": "add",
      "state": "acknowledged",
      "quoteItem": {
        "id": "quote-epl",
        "quoteId": "<EPL_QUOTE_ID>"
      },
      "product": {
        "productOffering": {
          "id": "CONNECT-ETHERNET-300"
        },
        "productConfiguration": {
          "@type": "urn:mef:lso:spec:cantata-sonata:epl:v0.1.0:order",
          "evcEndPoints": [
            {
              "uni": {
                "href": "urn:item:quote-uni-a"
              },
              "ingressBandwidthProfilePerClassofServiceName": [
                {
                  "classOfServiceName": "Basic",
                  "bwpFlow": {
                    "cir": {
                      "irValue": 300,
                      "irUnits": "MBPS"
                    }
                  }
                }
              ]
            },
            {
              "uni": {
                "href": "urn:item:quote-uni-z"
              },
              "ingressBandwidthProfilePerClassofServiceName": [
                {
                  "classOfServiceName": "Basic",
                  "bwpFlow": {
                    "cir": {
                      "irValue": 300,
                      "irUnits": "MBPS"
                    }
                  }
                }
              ]
            }
          ]
        }
      }
    },
    {
      "id": "order-xc",
      "action": "add",
      "state": "acknowledged",
      "quoteItem": {
        "id": "quote-xc",
        "quoteId": "<EPL_QUOTE_ID>"
      },
      "product": {
        "productOffering": {
          "id": "CROSS-CONNECT"
        },
        "productConfiguration": {
          "@type": "CROSS_CONNECT"
        }
      }
    }
  ],
  "stateChange": [
    {
      "state": "acknowledged",
      "reason": "Order received",
      "changeDate": "2026-12-18T13:02:35.703527+00:00"
    }
  ]
}
```

</details>

---

## Retrieval and filtering

Use resource ids for individual GETs and your own `externalId` for collection filters:

```bash
curl -sS "$BASE/productOfferingQualification/$POQ_ID" -H "x-api-key: $KEY"
curl -sS "$BASE/quote/$QUOTE_ID" -H "x-api-key: $KEY"
curl -sS "$BASE/productOrder/$ORDER_ID" -H "x-api-key: $KEY"

curl -sS -G "$BASE/productOfferingQualification" -H "x-api-key: $KEY" \
  --data-urlencode "externalId=buyer-demo-poq-001"
curl -sS -G "$BASE/quote" -H "x-api-key: $KEY" \
  --data-urlencode "externalId=buyer-demo-quote-001"
curl -sS -G "$BASE/productOrder" -H "x-api-key: $KEY" \
  --data-urlencode "externalId=buyer-demo-order-001"
```

Filters match the complete reference exactly within your buyer's records. URL-encode
query values, especially spaces, `#`, `+`, `&` and `/`; `--data-urlencode` does this.
Do not put `externalId` in the resource-id path segment.

A collection returns an array of summaries; follow an entry's `href` or GET its `id`
for the full resource. No match returns `200 []`. An illustrative order listing is:

```json
[
  {
    "id": "<ORDER_ID>",
    "href": "https://<host>/<stage>/billie/productOrder/<ORDER_ID>",
    "externalId": "buyer-demo-order-001",
    "state": "acknowledged",
    "orderDate": "2026-10-12T10:00:00Z"
  }
]
```

To list a page, use nonnegative `offset` and a positive `limit` (default 50):

```bash
curl -sS -G "$BASE/productOrder" -H "x-api-key: $KEY" \
  --data-urlencode "limit=10" --data-urlencode "offset=0"
```

All three collections accept `externalId`, `state`, `projectId`, `limit` and `offset`.
Only send `projectId` when you assigned one on creation. **Current limitation:** when
`externalId` is present, `state` is not applied. Filter the returned summaries by state
on your side if needed. Pagination has no cursor or total-count response, and filtered
pages can be shorter than requested; do not treat a short page as a complete export.

### Recovering after a timeout

A lost response does not prove a create failed. Retain the `externalId` you sent and
query the relevant collection before resending. An empty result immediately after a
create may be temporary; allow a short delay and check again. A duplicate reference
is refused rather than returning the original create response, so this is not a
general idempotency-key mechanism. In particular, do not retry an uncertain order
with a new reference or quote without first confirming its outcome with Cegecom.

---

## What we require of a request

MEF states most of this in `required` lists; a few rules are in prose and no schema
validator will catch them, so they are collected here.

**On every create (`POQ`, `Quote`, `Order`):**

| Field | Where | Notes |
|---|---|---|
| item `id` | every item | yours, and what relationships point at |
| item `action` | every item | must be `add` — see below |
| `product.productConfiguration` | every item | required for `add`; `@type` selects the product |
| `relatedContactInformation` | body (POQ, Order) | all four of `role`, `name`, `emailAddress`, `number` on each contact |

**Per endpoint:**

| Field | Where | Notes |
|---|---|---|
| `instantSyncQualification` | POQ | must be `true` |
| `instantSyncQuote` | Quote | must be `true` |
| `buyerRequestedQuoteLevel` | Quote | `budgetary` or `firm` |
| `productOrderContact` | Order contacts | at least one contact with this role |
| `quoteItem` (`quoteId` + `id`) | every order item | we require the quote |

**`externalId` is optional** on all three. Send one and it must be unique among your
records; omit it and you get our id only.

**Two things that must *not* be sent on an `add`:**

- `product.id` — it identifies an **in-service** product, so it has nothing to name on
  a create. This is not the item's own `id`, which *is* required. See
  [the six ids](#the-six-ids).
- anything under [Not yet implemented](#not-yet-implemented) — we refuse rather than
  accept and ignore.

### The MEF specification and optional fields

This API implements the MEF LSO Sonata **Billie** release. Request and response shapes
are those of the Billie API definitions, and the Access E-Line and Operator UNI
configurations are the Billie product schemas named by the URNs in this document
(`urn:mef:lso:spec:sonata:access-eline:v2.0.0:poq` and so on). MEF publishes both in the
[MEF LSO Sonata SDK](https://github.com/MEF-GIT/MEF-LSO-Sonata-SDK); use its Billie
release.

This document does not repeat the specification. It states what we require beyond it,
what we refuse, what our values mean, and the two configurations MEF does not define
([below](#internet-product-configuration)).

**Optional fields are accepted, kept and compared.** A field the schema allows and this
document does not mention is accepted, stored with your request and returned on the
answer, but we do not act on it. It still matters later, because of the next rule.

<a id="the-same-product-through-the-flow"></a>

**The same product through the flow.** A quote item must describe the same product as
the POQ item it names, and an order item the same as its quote item and that POQ item:
the offering, the location, the existing-product relationships (such as the ENNI) and
the whole `productConfiguration`. Every configuration field is compared, optional ones
included, in presence and value: both bandwidths and their units, the IPv4 prefixes,
anything else you sent. Nothing is inherited: a field sent on the POQ and left out of
the quote is a mismatch, and a quote reference alone does not describe the product.
Only three differences are allowed: the case of `productOffering.id`
(`connect-ethernet-uni` matches `CONNECT-ETHERNET-UNI`), for Connect-Ethernet the URN
suffix of `@type` (`:poq`, `:quote`, `:order`), and for the internet products an
omitted WAN prefix, which is the same as `"/30"`. A contract term stated on an order must also agree with
the quote. A mismatch is refused with `422 invalidValue`, with a `propertyPath` naming
the field.

The comparison is with our **answer**, not with your earlier request: a quote item is
compared with the POQ item as the POQ response returned it, and an order item with the
quote item as the quote response returned it. This matters when a POQ item named a
`productSpecification` instead of an offering: the POQ response names the offering we
chose in `productOffering.id`, and the quote and order must name that offering.
`productSpecification` itself is not compared.

**What we act on in a Connect-Ethernet configuration:**

| Field | Product | What we do with it |
|---|---|---|
| `@type` | both | selects the product; must be the URN for the endpoint you call, not `ACCESS_ELINE` or `OPERATOR_UNI` |
| `uniEp.ovcEndPointMap`, `enniEp.ovcEndPointMap` | Access E-Line | `mapType` must be `FORM_U` at the UNI and `FORM_E` at the ENNI; the ENNI's S-VLAN is `ovcEndPointMapFormE`, or `EndPointMapFormE` as Billie's schema spells it (see [S-VLANs on the ENNI](#s-vlans-on-the-enni)) |
| `ingressBandwidthProfilePerClassOfServiceName[].bwpFlow.cir` at `uniEp` and `enniEp` | Access E-Line | the rate, with `irUnits`: upload at the UNI, download at the ENNI. It must be the offering's rate |
| `listOfClassOfServiceNames`, `classOfServiceName` | Access E-Line | must be `Basic` |
| `product.productRelationship` with `ENNI_REFERENCE` | Access E-Line | your handover, which must be assigned to your API key |

The UNI's physical link (`listofPhysicalLinks`) is not checked by the API; agree it with
Cegecom.

**Required by the EPL order schemas, not by us.** Billie's EPL and Subscriber UNI
`:order` schemas mark fields required that we do not ask for yet, and our
[EPL order](#epl-order) examples leave them out:

- EPL: `availableMegLevel`, and on each `evcEndPoints` item `identifier` and
  `subscriberMegMip`;
- Subscriber UNI: `instantiation`, `listOfPhyLinks`, `linkAggregation`,
  `maximumServiceFrameSize`, `linkOAM`, `meg`, `l2cpAddressSet`, `l2cpPeering`.

An order without them is accepted. If your tooling checks requests against the schema
and adds them, they are accepted too, and kept and compared like any optional field
(see [The same product through the flow](#the-same-product-through-the-flow)): send
them on the POQ and quote as well, or the order is a mismatch.

### Internet product configuration

Online-Business (`BROADBAND`) and Online-Corporate (`DIA`) use Cegecom's own
configurations. MEF defines no schema for them, so this table is all of it:

| Field | | Meaning |
|---|---|---|
| `@type` | required | `BROADBAND` or `DIA` |
| `ipUni.egressBandwidthProfileEnvelope.cir` | required | the download rate: `irValue` and `irUnits` |
| `ipUni.ingressBandwidthProfileEnvelope.cir` | required | the upload rate: `irValue` and `irUnits` |
| `wanIpv4Prefix` | optional | see [IPv4 prefix options](#ipv4-prefix-options) |
| `lanIpv4Prefix` | optional | see [IPv4 prefix options](#ipv4-prefix-options) |

Both rates must equal the offering's: `ONLINE-BUSINESS-1000/500` is 1000 Mbps down and
500 Mbps up, `ONLINE-CORPORATE-200` is 200 Mbps both ways (see
[Products and terms](#products-and-terms)). Anything else in the configuration is
accepted and kept, as described above, and has no effect.

```json
{
  "@type": "BROADBAND",
  "ipUni": {
    "egressBandwidthProfileEnvelope": { "cir": { "irValue": 1000, "irUnits": "MBPS" } },
    "ingressBandwidthProfileEnvelope": { "cir": { "irValue": 500, "irUnits": "MBPS" } }
  }
}
```

### IPv4 prefix options

Online-Business (`BROADBAND`) and Online-Corporate (`DIA`) accept two optional
fields inside `product.productConfiguration` in POQ, Quote and Order requests:

- `wanIpv4Prefix`: select a WAN prefix; omission selects `/30`.
- `lanIpv4Prefix`: select a LAN prefix; omission selects no LAN option.

POQ, Quote and Order responses explicitly include `wanIpv4Prefix: "/30"` when
WAN was omitted. A selected WAN prefix is preserved; no LAN default is added.

Send either field or both. A LAN-only selection also receives the default WAN
`/30`. Availability is checked separately for LAN and WAN in the option catalogue
and can change without an API update. For example, inside `productConfiguration`:

```json
{
  "@type": "BROADBAND",
  "wanIpv4Prefix": "/30",
  "lanIpv4Prefix": "/29"
}
```

Keep both selections the same through POQ, Quote and Order
([the same product through the flow](#the-same-product-through-the-flow)): omission
and an explicit `"/30"` are equivalent for WAN only. Values must use IPv4 prefix
notation from `/0` to `/32`. Malformed values, including `null`, and use on Ethernet
products return
`422 invalidValue`. A valid prefix absent from the catalogue returns
`422 referenceNotFound` during POQ or Quote. These errors identify the field with
`propertyPath`. Order checks the agreed configuration and uses the quoted price.

The charges for the selected prefixes, including the default WAN `/30`, are included
in the item's price: a quote returns one recurring and one installation charge per
priced item. Prices are those agreed for your account.

<a id="the-five-ids"></a>

### The six ids

Easy to conflate, and only one of them is forbidden on an `add`:

| Field | Identifies | On `add` |
|---|---|---|
| `…Item[].id` | your own name for this item | **required** |
| `…ItemRelationship[].id` | another item in the same request | fine |
| `product.productRelationship[].id` | a referenced product, e.g. an ENNI | fine |
| `product.productOffering.id` | a catalogue entry | **required** on every Quote and Order item |
| `product.productSpecification.id` | a category of product | POQ only, in place of the offering |
| `product.id` | an **in-service** product | **refused** |

---

## Endpoints

### Address validation

```
POST /geographicAddressValidation
```

Takes an address, returns the closest matches and an id for each.

```json
{
  "provideAlternative": true,
  "submittedGeographicAddress": {
    "@type": "FieldedAddress",
    "streetName": "Rue de Gibraltar", "streetNr": "18",
    "postcode": "1624", "city": "Luxembourg", "country": "Luxembourg"
  }
}
```

Take `bestMatchGeographicAddress.id` and use it as a `place` on the next step.

**What comes back.** `validationResult` is one of Billie's three values:

| `validationResult` | Carries | Meaning |
|---|---|---|
| `success` | `bestMatchGeographicAddress` | the building you sent |
| `partial` | `alternateGeographicAddress` only | no exact match; these are the buildings in the same postcode that may be the one you meant, best first (see [When there is no exact match](#a-quarter-as-the-city)). Review one before using its id |
| `fail` | neither | no match, and no alternatives (or you sent `provideAlternative: false`) |

The best match and each alternative is **our** record of the building: a
`FieldedAddress` with `id`, `href`, and the street, number, postcode and city as we
hold them (`RUE DE L'ETANG`, not the spelling you sent). The number is split into
MEF's fields: `12A` is `"streetNr": "12", "streetNrSuffix": "A"`, and a building
numbered `20-22` is `"streetNr": "20", "streetNrLast": "22"`. Your request is
returned unchanged as `submittedGeographicAddress`. Alternatives are only offered
when there is no best match.

**How an address is matched.** Within the postcode you give, the street is compared
without regard to case, accents, a leading street type (`Rue de`, `Avenue`, `Av.`),
or how punctuation is written: `Rue de l'Etang`, `rue de l’étang` and
`Rue de l Etang` are the same street. The house number must be the building's own
(`4A` and `4a` agree; `4` does not match `4A`). Send it in `streetNr`, or split
across `streetNrSuffix` and `streetNrLast` as MEF intends - `"streetNr": "4",
"streetNrSuffix": "A"` is `4A`. `streetNr` may be omitted for a building that has
none. The postcode may carry the country prefix (`L-1624`). `streetName`,
`postcode` and `city` must be present. Send the **commune** of the postcode in
`city` (`Luxembourg` for `2350`), and a quarter or village, if you have one, in
`locality` (`Gasperich`); `locality` is accepted and not used. A best match must be in
the `city` you send. If the address is held in more than one city of the postcode
and you send an empty `city`, there is no best match: you receive `partial` with
each.

<a id="a-quarter-as-the-city"></a>

**When there is no exact match.** Unless you send `provideAlternative: false`, you receive the
buildings in the postcode you sent that may be the one you meant, from the first of
these that finds any - never padded with the next:

1. your street and number, in a different city - a quarter sent as the city, for
   example. All of them;
2. your street, the same number with another suffix or range (`3A`, `3-5` for `3`;
   never `30`). All of them;
3. your street, the nearest other numbers, nearest first. At most 20;
4. other streets that contain every word of yours, in any order, ignoring `de`,
   `du`, `la` and similar (`Rue Piret` finds `RUE JEAN PIRET`), your number first.
   At most 20.

Spelling mistakes are not corrected, and we do not look outside the postcode. A
quarter sent as the city:

```json
{
  "provideAlternative": true,
  "submittedGeographicAddress": {
    "@type": "FieldedAddress",
    "streetName": "Rue Jean Piret", "streetNr": "3",
    "postcode": "2350", "city": "Gasperich", "country": "Luxembourg"
  }
}
```

is answered with our address, in Luxembourg:

```json
{
  "validationResult": "partial",
  "provideAlternative": true,
  "submittedGeographicAddress": {
    "@type": "FieldedAddress",
    "streetName": "Rue Jean Piret", "streetNr": "3",
    "postcode": "2350", "city": "Gasperich", "country": "Luxembourg"
  },
  "alternateGeographicAddress": [
    {
      "id": "696001023500100002",
      "href": "https://<host>/<stage>/billie/geographicAddress/696001023500100002",
      "@type": "FieldedAddress",
      "streetName": "RUE JEAN PIRET", "streetNr": "3",
      "postcode": "2350", "city": "LUXEMBOURG", "country": "Luxembourg",
      "hasPublicSite": false, "allowsNewSite": true
    }
  ]
}
```

Use that `id` as the `place` of your POQ.

**What we refuse, with `422 invalidValue`:**

| You send | `propertyPath` | Why |
|---|---|---|
| a `country` other than Luxembourg (`Luxembourg`, `LU`, `LUX`, `Luxemburg`, `Lëtzebuerg` are all accepted; omitted means Luxembourg) | `.../country` | we hold Luxembourg addresses only |
| `"@type": "FormattedAddress"` | `.../@type` | we match fielded addresses; send the street, number, postcode and city as separate fields |
| `"@type": "MEFGeographicPoint"` or `"GeographicAddressLabel"` without an `associatedGeographicAddress` | `.../@type` | we do not look addresses up by coordinates or by label |

A `MEFGeographicPoint` or `GeographicAddressLabel` that carries an
`associatedGeographicAddress` is validated by that fielded address. `@type` may be
omitted, and is then taken to be `FieldedAddress`.

**Floors, flats and rooms (units).** A building may have units: flats, offices,
shops and technical rooms, each with its own id (the building id followed by
`#` and seven digits, e.g. `696001023500100002#0000011`). To validate one, send the
building's address with a `geographicSubAddress`:

```json
{
  "provideAlternative": true,
  "submittedGeographicAddress": {
    "@type": "FieldedAddress",
    "streetName": "Rue Jean Piret", "streetNr": "3",
    "postcode": "2350", "city": "Luxembourg", "country": "Luxembourg",
    "geographicSubAddress": {
      "levelType": "FLOOR", "levelNumber": "3",
      "subUnit": [{ "subUnitType": "FLAT", "subUnitNumber": "302" }]
    }
  }
}
```

The building is matched first, as above; only then its units. A unit matches when
its floor equals `levelNumber` (compared as a number, so `03` is `3`) and its
apartment equals one of the `subUnitNumber`s, ignoring only case and spacing.
`levelType`, `subUnitType` and `buildingName` are not compared.

- **Exactly one unit matches:** `success`, and that unit is the best match, with its
  floor and apartment in `geographicSubAddress` as we hold them.
- **Otherwise** `partial`: the building first (you may always qualify the building
  itself), then the units of the floor you stated, or every unit of the building
  when you stated no floor or it has no units on that floor. With
  `provideAlternative: false`, `fail`.

**Apartments are matched exactly as we hold them, and not interpreted.** We hold
each unit's designation as it is recorded for the network: often a floor-and-number
code (`302` is floor 3, unit 02), sometimes with the label on the door (`101 (A35)`),
sometimes a room name (`LOCAL TECHNIQUE`). Flat `2` on floor 3 does not match `302`; you receive
the floor's units to choose from instead. Every unit is returned with
`subUnitType: UNIT`, because we do not know whether it is a flat, a shop or a room.

A unit id is used exactly like a building id: as the `place` of a POQ, Quote or
Order, and with `GET /geographicAddress/{id}` (encode `#` as `%23` in the URL).
A unit is qualified on its building's network.

**Datacenter addresses have no units.** There, a `geographicSubAddress` is not
matched and the datacenter building is the answer; order to the building.

### Retrieve an address

```
GET /geographicAddress/{id}
```

Returns the address an id names, building or unit, exactly as validation answered
it: the `href` on every validated address points here. A unit id's `#` is sent
encoded, `%23`. `404 notFound` for an id we do not hold.

**Address ids changed format on 13 November 2026.** An id obtained before then is
answered `422 referenceNotFound` on a POQ; validate the address again to obtain its
current id.

### Datacenter sites

```
GET /geographicSite
GET /geographicSite/{id}
```

Lists the datacenters where we are present, in Billie's `GeographicSite` shape
(MEF 122). An [EPL](#epl-to-a-datacenter) ends at one of them: name it by its `id`
in a `GeographicSiteRef`. Every authenticated caller gets the same list. It is read live, so a
datacenter we add or remove appears or disappears here at once. Store a site's `id`,
not its position in the list or its count.

**A site's `id` is its building's address id.** It is the same id that address
validation answers for that building. You can use it as an address id, and
`GET /geographicAddress/{id}` answers it. Each site's `place` holds that address.

```json
[
  {
    "id": "696001012340100001",
    "href": "https://<HOST>/main/billie/geographicSite/696001012340100001",
    "name": "Example Operator - DC1",
    "siteType": "public",
    "place": [
      {
        "id": "696001012340100001",
        "href": "https://<HOST>/main/billie/geographicAddress/696001012340100001",
        "@type": "FieldedAddress",
        "streetName": "RUE DE L'EXEMPLE",
        "streetNr": "12",
        "streetNrSuffix": "A",
        "postcode": "1234",
        "city": "LUXEMBOURG",
        "country": "Luxembourg"
      }
    ]
  }
]
```

| Field | Meaning |
|---|---|
| `id` | the site, and its building's address id |
| `name` | the operator and the datacenter's name |
| `siteType` | always `public`: Billie's `siteType` says whether a site's existence is public, not what kind of site it is, and a datacenter meet-me room is MEF's own example of a public site |
| `place` | one FieldedAddress, the building as address validation answers it |

**Filter.** `siteType` is the only filter. `?siteType=public` lists every site and
`?siteType=private` lists none. Any other value is `400 invalidQuery`, and an empty
value is `400 missingQueryValue`. Billie's other filters (`name`, `city`, `postcode`
and the rest) are not served and are ignored: `?name=...` returns the whole list,
not the sites that match. The list is short enough to filter yourself.

`GET /geographicSite/{id}` answers one site exactly as the list gives it. An id that
is not one of our datacenters, including the address id of any other building, is
`404 notFound`.

### Your ENNIs

```
GET /enni
```

Lists **your own** ENNIs, the handovers between our network and yours. These are
what an Access E-Line ends at. With none, buy an [EPL to a datacenter](#epl-to-a-datacenter)
instead. This is a **Cegecom extension**, not part of MEF
Billie. Billie's way to list them is its Product Inventory API, which we do not serve.

You see only the ENNIs assigned to your API key's account, never another operator's.
If you have none, the answer is an empty list `[]`. The list is read live, and there
is no `/{id}` or filter. A failure to read it is `500 internalError`, never an empty
list.

```json
[
  {
    "wNumber": "W.11.1234.1001",
    "carrier": "Example Carrier SA",
    "locationDescription": "Example DC, room 2",
    "capacityMbps": 10000,
    "freeMbps": 8350
  }
]
```

| Field | Meaning |
|---|---|
| `wNumber` | our reference for the ENNI. Send it as `<ENNI_ID>` in a Connect-Ethernet request, bare or as `<your-ref>#<wNumber>` |
| `carrier` | the operator the handover is with |
| `locationDescription` | where the ENNI is, as free text. It is not a validated address |
| `capacityMbps` | the ENNI's total capacity, in Mbps |
| `freeMbps` | the capacity not yet used, in Mbps. It can be negative when the ENNI is overbooked. We do not refuse a service for lack of ENNI capacity |

S-VLANs in use are not listed.

---

### Product Offering Qualification

```
POST /productOfferingQualification
GET  /productOfferingQualification/{id}
GET  /productOfferingQualification?externalId=&limit=&offset=
```

Asks whether we can deliver a product at a location. Each item is answered
independently with a `serviceabilityConfidence`:

| Value | Meaning |
|---|---|
| `green` | serviceable |
| `yellow` | probably serviceable, subject to a feasibility check |
| `red` | not automatically serviceable — contact us for manual verification |

A successful `POST` returns **`201 Created`**.

**Installation interval.** A green or yellow item carries an `installationInterval`
of **40 working days** (`"units": "businessDays"`), the same for every product. Read
both `amount` and `units`.

**A red item promises nothing.** It carries no `installationInterval`, and
`subjectToFeasibilityCheck` is `false`: no check is scheduled on our side. Its
`serviceabilityConfidenceReason` asks you to contact us by email for manual
verification; our address is in `relatedContactInformation` on the same response.

**Handover capacity is not checked.** For an Access E-Line we confirm that the ENNI
you name exists and is assigned to your API key. We do not check its remaining
capacity; managing the aggregate carried over your handover is yours.

<a id="s-vlans-on-the-enni"></a>

**S-VLANs on the ENNI.** An Access E-Line POQ must name the S-VLAN in
`enniEp.ovcEndPointMap.ovcEndPointMapFormE`, and it must be free on that ENNI and
between 2 and 4094. This is our rule rather than MEF's, which requires the S-VLAN
only on the order (see [Where we are narrower than MEF](#where-we-are-narrower-than-mef)).

Billie's schema spells the list `EndPointMapFormE`, without `ovc`; we accept either
spelling, but not both in one request (`422 invalidValue`). The examples use
`ovcEndPointMapFormE`. Whichever you choose, use it at every step: the quote and order
are compared with the POQ.

- If the list is absent or empty, the POQ is refused with `422 missingProperty`.
  Your quote and order must carry the same S-VLAN as the POQ, so it cannot be added
  later.
- If it is already in use, the POQ is refused with `422 invalidValue`. The message
  lists free S-VLANs to choose from, and `propertyPath` points to the id.
- Two items of one request may not ask for the same S-VLAN on the same ENNI.
- A POQ does not hold the S-VLAN for you. It is checked against the S-VLANs in use
  at the time you ask; it becomes yours when the service is delivered.


**Two ways to ask.** Name a `productOffering.id` from our catalogue, or name a
`productSpecification.id` and let us answer with the offering that fits — MEF's
*specification mode*, and the right choice when you want to know what we would sell you
rather than whether a specific SKU is available. Specification mode is currently
supported for Connect-Ethernet (see
[Connect-Ethernet integration](#connect-ethernet-integration)); Online-Business and
Online-Corporate requests must name a product offering. The offering we choose comes
back on the answer, and that is what you quote against.

An item may inherit another item's location through
`qualificationItemRelationship: UNI_REFERENCE`, which is how a connection between two
ends is described without repeating the address.

An EPL is the exception to "independently": it takes the worse of its two UNIs'
answers, and a cross-connect its UNI Z's. See
[EPL to a datacenter](#epl-to-a-datacenter).

---

### Quote

```
POST /quote
GET  /quote/{id}
GET  /quote?externalId=&limit=&offset=
```

Prices what a POQ said is serviceable. `productOfferingQualificationItem` on a quote
item links back to the qualification — both halves, `productOfferingQualificationId`
and `id`, because one qualification can answer several products.

**Firm or budgetary** (`buyerRequestedQuoteLevel`, required):

| | `firm` | `budgetary` |
|---|---|---|
| What it is | a committed price you can order | an indication of price, to plan or negotiate with |
| `productOfferingQualificationItem` on every item | **required** (`422 missingProperty` if absent) | optional |
| `quoteLevel` in the answer | `firm`, or `firmSubjectToFeasibilityCheck`; **absent** when the quote is `unableToProvide` | `budgetary`, in every state |
| `state` in the answer | `approved.orderable` | `answered` |
| Can be ordered | yes | **no**: request a firm quote to order |

**What the POQ answered decides what the quote promises,** item by item:

| POQ item | Quote item (firm) |
|---|---|
| `green` | priced, `approved.orderable`; level `firm` |
| `yellow`, or `subjectToFeasibilityCheck: true` | priced, `approved.orderable`, `subjectToFeasibilityCheck: true`; level `firmSubjectToFeasibilityCheck` |
| `red` | `unableToProvide`: no price, no installation interval; `terminationError` says why |

The quote's `quoteLevel` is that of its least committed item. If any item is
`unableToProvide`, so is the quote, and it cannot be ordered; qualify again, or quote
only the items that can be provided. A budgetary quote naming a `red` POQ item is
also `unableToProvide`.

**A quote we cannot provide says why.** A firm quote in `unableToProvide` has no
`quoteLevel`: it commits to nothing (MEF 80, Table 30); `buyerRequestedQuoteLevel`
still echoes what you asked. Each item we cannot provide carries one
`terminationError` entry, with `code` `otherIssue` and a `propertyPath` pointing at
its `productOfferingQualificationItem`, and the quote's `stateChange` reason names
those items.

**A POQ supports a quote until its `guaranteedUntilDate`.** A quote naming a POQ item
past that date is refused with `422 invalidValue` on
`productOfferingQualificationId`; qualify again.

**Every item needs an install location:** `product.place`, or for an Access E-Line its
UNI's, for an EPL its UNI A's, and for a cross-connect its UNI Z's. An item with neither is refused with `422 missingProperty` on
`/quoteItem/{n}/product/place`; a cross-connect is refused earlier, on its
relationships, because it must always name its UNI Z.

Each item must describe the product its POQ item qualified: see
[the same product through the flow](#the-same-product-through-the-flow).

The answer carries, per item, a `quoteItemPrice` (non-recurring and recurring),
`quoteItemTerm`, and an installation interval of 40 working days, the same interval
the POQ states (none of these on an `unableToProvide` item). A successful `POST`
returns **`201 Created`** - also when the answer is `unableToProvide`: the quote exists,
and says what we cannot provide.

**A quote is valid for 90 days.** The quote carries a `validFor` window, and an order
placed after `validFor.endDateTime` is refused with `422 invalidValue` on the quote
reference; request a new quote. The quote's `state` is not changed when the window
closes - it continues to read `approved.orderable` - so check the date, not only the
state. A quote issued earlier keeps the window printed on it.

**Every quote item names its offering.** `product.productOffering.id` is required on
each item, including the UNI; use the ids the POQ answer returned. A quote item that
names only a `productSpecification` is refused with `422 missingProperty`.

**A quote item comes back under the id you gave it.** We do not rename items.

**Some items are delivered but not charged.** A UNI port supplied with an Access E-Line
or an EPL is priced as part of the connection, so its `quoteItemPrice` is an empty array.
This means no separate charge is quoted for the port, rather than a zero-priced
standalone product.

The port's offering is `CONNECT-ETHERNET-UNI`. It carries no rate, because a UNI item
states none — the bandwidth belongs to the Access E-Line that terminates on it, and
that is the item the price is on. Name it on the UNI quote item; the POQ answer returns
it, so you can take it from there rather than hard-coding it. Any other offering id on
a UNI item is refused with `422 referenceNotFound`.

**An EPL and its cross-connect** are priced as set out under
[EPL quote](#epl-quote), and the request shape is checked as at POQ.

**One Access E-Line per UNI.** Each Access E-Line names the UNI it terminates on, each
UNI carries exactly one Access E-Line, and a UNI is not quoted without one. A second
connection needs a second UNI in the same quote. Item ids must be unique within the
quote.

**One class of service.** We supply a single Ethernet service level, named `Basic`.
Wherever a Connect-Ethernet configuration names a class of service -
`listOfClassOfServiceNames`, or `classOfServiceName` on a bandwidth profile - it must
be `Basic`; any other name is refused with `422 invalidValue`. This applies to POQ and
Quote alike.

---

### Decline a quote

```
POST /rejectQuote
```

```json
{ "quoteId": "Quote_...", "reason": "sourced elsewhere" }
```

Moves an orderable quote to `declined`. `reason` is optional. The response is the same
shape as the request. This operation accepts POST only; unsupported methods return
`501 notImplemented`.

**The endpoint is named `rejectQuote` and the state is `declined`** — that is not a
mistake on either side. MEF 80 defines one operation, *Cancel or Decline Quote*, and the
API splits it by name; this is the Decline half. `rejected` in MEF is a seller-side
validation outcome on the deferred flow, which we do not serve.

`POST /cancelQuote` is **not served**: MEF 80 allows `cancelled` only from `inProgress`,
and a synchronous quote never passes through that state.

#### Quote states

| State | How it is reached |
|---|---|
| `approved.orderable` | we answered your quote request |
| `declined` | you called `POST /rejectQuote` |
| `accepted` | **you placed an order against it** |
| `expired` | refused for ordering. The state is not set automatically; a quote past `validFor.endDateTime` is refused on its date |

`accepted`, `declined` and `expired` are final. An accepted quote cannot be declined and
cannot be ordered a second time.

---

### Product Order

```
POST /productOrder
GET  /productOrder/{id}
GET  /productOrder?externalId=&limit=&offset=
```

Orders one or more items of a quote. `MEFQuoteItemRef` names **one** quote item, so a
two-item quote needs two order items. A successful `POST` returns **`201 Created`**.

Every order item names its `product.productOffering.id` - the offering of the quote
item it orders - or is refused with `422 missingProperty`. Order item ids must be
unique, and a quote item can be ordered once: two order items naming the same quote
item are refused.

**An Access E-Line and its UNI are ordered together.** Ordering either without the
other is refused with `422 invalidValue`. So are an EPL and both its UNIs, and a
cross-connect and its EPL: see [EPL order](#epl-order).

**Placing an order accepts its quote** — MEF 80: *"The ACCEPTED state is set by the
Seller. It is triggered by a Product Order."* The order and the acceptance are written
together; neither can happen without the other.

Each item must describe the product its quote item priced, which is also checked
against that item's POQ item: see
[the same product through the flow](#the-same-product-through-the-flow).

Only a quote in `approved.orderable`, and still inside its `validFor` window, may be
ordered. Placing the Order moves it to
`accepted`, so each quote may be used once. Other states, including `accepted`,
`declined` and `inProgress`, return `422 invalidValue` on the quote reference.
The state check and Order writes are enforced in one transaction, including when
Orders arrive concurrently. Request a new quote for another order.

#### Order states

An order is answered `acknowledged`, and Cegecom moves it from there; a buyer cannot
set it. The usual path is `acknowledged` -> `inProgress` -> `completed`.

| State | Meaning | Final |
|---|---|---|
| `acknowledged` | received and accepted for processing; nothing delivered yet | |
| `inProgress` | being delivered. A delay is explained in the latest `stateChange` entry's `changeReason`; the state stays `inProgress` | |
| `held.assessingCharge` | paused while an additional charge is assessed | |
| `partial` | some items delivered and others not | |
| `completed` | delivered | yes |
| `failed` | could not be delivered | yes |
| `rejected` | not accepted for delivery | yes |
| `cancelled` | cancelled before delivery | yes |

There are no notifications: retrieve the order with `GET /productOrder/{id}` to follow
it. Delivery takes weeks (the quote states the installation interval), so checking
each open order a few times a day is enough. Read `state` and `stateChange`; an HTTP
`200` only means the read succeeded. Each item's state follows the order's
(`held.assessingCharge` shows as `held` on an item), except in `partial`, where every
item keeps its own.

---

### Product catalogue

```
GET /productOffering
```

Lists every offering **you** can quote, with what you need to build a request for it.
No prices: those come from a quote. This is a **Cegecom extension**, not part of MEF
Billie, which defines no catalogue API.

The list is read live from the catalogue Quote prices from, and is specific to your
API key: an offering, contract term or option appears only if a quote for it would be
accepted for you. One call returns the whole list; there is no `/{id}`, filter or
pagination. A failure to read the catalogue is `500 internalError`, never an empty
list.

```json
[
  {
    "id": "CONNECT-ETHERNET-300",
    "name": "Connect-Ethernet",
    "productConfigurationType": {
      "poq": "urn:mef:lso:spec:sonata:access-eline:v2.0.0:poq",
      "quote": "urn:mef:lso:spec:sonata:access-eline:v2.0.0:quote",
      "order": "urn:mef:lso:spec:sonata:access-eline:v2.0.0:order"
    },
    "productConfigurationTypes": [
      {
        "name": "Access E-Line",
        "poq": "urn:mef:lso:spec:sonata:access-eline:v2.0.0:poq",
        "quote": "urn:mef:lso:spec:sonata:access-eline:v2.0.0:quote",
        "order": "urn:mef:lso:spec:sonata:access-eline:v2.0.0:order"
      },
      {
        "name": "EPL",
        "poq": "urn:mef:lso:spec:cantata-sonata:epl:v0.1.0:poq",
        "quote": "urn:mef:lso:spec:cantata-sonata:epl:v0.1.0:quote",
        "order": "urn:mef:lso:spec:cantata-sonata:epl:v0.1.0:order"
      }
    ],
    "bandwidth": { "downMbps": 300, "upMbps": 300 },
    "terms": ["12", "36"],
    "soldSeparately": true
  },
  {
    "id": "CONNECT-ETHERNET-UNI",
    "name": "Connect-Ethernet UNI",
    "productConfigurationType": {
      "poq": "urn:mef:lso:spec:sonata:carrier-ethernet-operator-uni:v2.0.0:poq",
      "quote": "urn:mef:lso:spec:sonata:carrier-ethernet-operator-uni:v2.0.0:quote",
      "order": "urn:mef:lso:spec:sonata:carrier-ethernet-operator-uni:v2.0.0:order"
    },
    "productConfigurationTypes": [
      {
        "name": "Operator UNI",
        "poq": "urn:mef:lso:spec:sonata:carrier-ethernet-operator-uni:v2.0.0:poq",
        "quote": "urn:mef:lso:spec:sonata:carrier-ethernet-operator-uni:v2.0.0:quote",
        "order": "urn:mef:lso:spec:sonata:carrier-ethernet-operator-uni:v2.0.0:order"
      },
      {
        "name": "Subscriber UNI",
        "poq": "urn:mef:lso:spec:cantata-sonata:carrier-ethernet-subscriber-uni:v0.1.0:poq",
        "quote": "urn:mef:lso:spec:cantata-sonata:carrier-ethernet-subscriber-uni:v0.1.0:quote",
        "order": "urn:mef:lso:spec:cantata-sonata:carrier-ethernet-subscriber-uni:v0.1.0:order"
      }
    ],
    "soldSeparately": false
  },
  {
    "id": "CROSS-CONNECT",
    "name": "Cross-connect",
    "productConfigurationType": "CROSS_CONNECT",
    "soldSeparately": false
  },
  {
    "id": "ONLINE-CORPORATE-200",
    "name": "Online-Corporate",
    "productConfigurationType": "DIA",
    "bandwidth": { "downMbps": 200, "upMbps": 200 },
    "terms": ["12", "36"],
    "soldSeparately": true,
    "options": [
      { "id": "WAN-PREFIX-29", "field": "wanIpv4Prefix", "type": "WAN", "prefix": "/29" },
      { "id": "WAN-PREFIX-30", "field": "wanIpv4Prefix", "type": "WAN", "prefix": "/30", "default": true },
      { "id": "LAN-PREFIX-29", "field": "lanIpv4Prefix", "type": "LAN", "prefix": "/29" }
    ]
  }
]
```

| Field | Use it as |
|---|---|
| `id` | `product.productOffering.id` |
| `productConfigurationType` | `product.productConfiguration.@type`. For Connect-Ethernet, the URN for the endpoint you are calling - each endpoint accepts only its own. On a Connect-Ethernet offering it is the Access E-Line's (or Operator UNI's) |
| `productConfigurationTypes` | Connect-Ethernet only: every product the offering can be quoted as, by `name`, with its URN per endpoint. `CONNECT-ETHERNET-<rate>` is an Access E-Line or an [EPL](#epl-to-a-datacenter); `CONNECT-ETHERNET-UNI` is an Operator UNI or a Subscriber UNI |
| `bandwidth` | the rates your request must state, in Mbps |
| `terms` | the contract terms, in months, you can quote |
| `soldSeparately` | `false` for the UNI: quote and order it with its Access E-Line or EPL, never alone. `false` for the cross-connect: quote and order it with its EPL. Neither carries a term or bandwidth |
| `options` | Online-Business and Online-Corporate only. Put `prefix` in the property `field` names. The option marked `default` is what you get when you state no WAN prefix |

---

## Errors

Service-generated errors carry `code`, `message` and `reason`. A `422` body **is a
JSON array**. An entry may also carry `propertyPath`, a JSON Pointer to the property
at fault; clients must handle entries where it is absent. Validation currently stops
at the first failure, so the array normally contains one entry. Authentication and
routing errors generated before the service may use a different body.

```json
[
  {
    "code": "missingProperty",
    "propertyPath": "/productOrderItem/0/id",
    "reason": "productOrderItem[0].id is required",
    "message": "productOrderItem[0].id is required: it is the identifier you will use to match our answer to this item."
  }
]
```

Every other status is a single object.

| Status | Code | When |
|---|---|---|
| **400** | `invalidBody` | the body is missing, is not valid JSON, or is not a JSON object |
| **403** | — | missing or unknown API key: the gateway answers `{"message": "Forbidden"}`, not an error entry |
| **403** | `accessDenied` | the key is known but not yet set up for an account; contact Cegecom |
| **404** | `notFound` | `GET /{id}` — no such resource of yours |
| **422** | `missingProperty` | a required property is absent |
| **422** | `invalidValue` | a property has a value we cannot accept |
| **422** | `invalidFormat` | a value does not match the expected format |
| **422** | `referenceNotFound` | a reference in the body names nothing we hold |
| **422** | `unexpectedProperty` | a property we do not support was sent |
| **500** | `internalError` | our fault. Nothing was created or changed: a create that cannot be stored returns this and no id, and a decline that cannot be stored leaves the quote as it was |
| **501** | `notImplemented` | method not served on this path |

**404 and 422 do not overlap.** A `GET /{id}` for an unknown id is `404 notFound` — the
URL names no resource. An unknown id *inside a body* is `422 referenceNotFound` — the
request is well formed and one of its references does not resolve. That is how MEF
declares them, and every one of our endpoints follows it.

An empty listing is `200 []`, not a 404: the collection exists and is empty.

---

## Where we are narrower than MEF

A seller may serve less than the specification allows. These are ours, and each is a
decision rather than a gap:

| Rule | Why |
|---|---|
| **`action` must be `add`** | `modify` and `delete` act on an in-service product; we do not implement either |
| **Synchronous only** | `instantSync*: false` is refused rather than answered as though it were true |
| **A quote reference on every order item** | we cannot price an order without the quote that priced it |
| **`productConfiguration` required on an `add`** | MEF requires it; we enforce it |
| **An Access E-Line must be quoted with its UNI** | we do not sell the port separately, and have no UNI inventory to reference |
| **One Access E-Line per UNI** | an additional service needs another UNI |
| **`productOffering.id` on every Quote and Order item** | MEF leaves it optional; we price and provision by offering, so the buyer states which one |
| **The only class of service is `Basic`** | we supply one Ethernet service level |
| **The ENNI S-VLAN is required from the POQ on** | MEF requires it only on the order. The quote and order must match the POQ, so an S-VLAN left out of the POQ could never be added, and we check it is free when you qualify. See [S-VLANs on the ENNI](#s-vlans-on-the-enni) |
| **An order is refused after its quote's `validFor.endDateTime`** | a quote is a price for 90 days |
| **No `POST /cancelQuote`** | unreachable for a synchronous seller — see [Decline a quote](#decline-a-quote) |
| **`GET /geographicSite` filters on `siteType` only** | the list is our datacenters, short enough to take whole - see [Datacenter sites](#datacenter-sites) |

---

## Not yet implemented

These are **refused with `422 unexpectedProperty`** rather than accepted and ignored,
so that a successful create response never implies we agreed to something we do not do:

| Property | On | Why |
|---|---|---|
| `expediteIndicator` | order item | no expedite path and no expedited price |
| `coordinatedAction` | order item | we provision in no guaranteed order |
| `tspRestorationPriority` | order item | a United States scheme (ATIS-0404001) |

Only a *stated* request is refused — `expediteIndicator: false` asks for nothing and is
accepted.

**Carried but not acted on here** — `billingAccount`, `endCustomerName`,
`relatedBuyerPON`. They are stored with your request and echoed on the response; no part
of this API acts on them.

**Not served at all:** `POST /cancelQuote`, the notification hub (`POST /hub`), and
product inventory.

---

## About this document

**Reviewed against the current implementation on 30 November 2026.** The request
examples are checked with the request validators; they are not promises of
serviceability or price. The Online-Business and Connect-Ethernet worked flows, retrieval,
`externalId` filters and quote decline were run against the staging API on 26 and 30
November 2026, and the example responses come from those runs, with ids, S-VLANs and
amounts replaced. Connect-Ethernet was tested with an authorised test ENNI; use your
own assigned handover reference when integrating.

Apart from the placeholders in angle brackets, every value in a request example is
one of two kinds.

**Examples you may change.** Choose values that match the service agreed with Cegecom:

- the address: street, number, postcode, city, and a unit's `levelNumber` and
  `subUnitNumber` (`levelType` and `subUnitType` are not compared)
- the contact details: `name`, `emailAddress` and `number` (use your own)
- your own references: item ids, `externalId`, and the `reason` of a decline
- `buyerRequestedQuoteLevel`: `firm` or `budgetary` (see [Quote](#quote))
- `provideAlternative`: `true` (also when omitted) asks address validation for
  alternatives when there is no exact match; MEF asks you to always send `true`
- the product choices: bandwidths (`irValue`), the contract term
  (`requestedQuoteItemTerm.duration.amount`, in months) and the IPv4 prefixes, within
  what [`GET /productOffering`](#product-catalogue) lists for you
- for Connect-Ethernet: the CE-VLAN (`ovcEndPointMapFormU`), the ENNI S-VLAN
  (`ovcEndPointMapFormE`), the physical link (`listofPhysicalLinks`), and
  `envelopeId`, which is kept and returned but not acted on

**Fixed values, sent as shown:**

- `action`: `add`
- `instantSyncQualification` and `instantSyncQuote`: `true`
- `irUnits`: `MBPS`, in upper case (or another unit MEF spells this way; see
  [Products and terms](#products-and-terms))
- the term's `units`: `calendarMonths`. Any other unit is refused with
  `422 invalidValue`; terms are sold in whole months
- `@type` of the product: `BROADBAND` or `DIA` for the internet products; for
  Connect-Ethernet, the URN ending in the endpoint you call (`:poq`, `:quote`,
  `:order`). See [Products and terms](#products-and-terms)
- `@type` elsewhere: `FieldedAddress` for an address, and `GeographicAddressRef` or
  `GeographicSiteRef` for a `place`. Both are accepted, but use the same one at every
  step: the `place` is compared like the rest of the product
- the roles: `INSTALL_LOCATION` for a `place`; `productOrderContact` on at least one
  order contact (required); `buyerContactInformation`, MEF's role for your contact,
  on a POQ or quote contact
- `relationshipType`: `UNI_REFERENCE` and `ENNI_REFERENCE`
- `mapType`: `FORM_U` at the UNI and `FORM_E` at the ENNI
- the class of service: `Basic`
- the specification ids: `UNISpec` and `ELineSpec`
- the UNI's offering id: `CONNECT-ETHERNET-UNI`. Other offering ids come from
  [`GET /productOffering`](#product-catalogue) or the POQ response.

---

## Changelog

Newest first. Each entry is tagged:

- **Breaking** - a request that was accepted before can now be refused or answered
  differently. Review it if you integrated before that date.
- **Additive** - something new and optional. Nothing you send today changes.

An entry headed **Upcoming** is on the staging environment and not yet in
production. It is dated with the day it reaches production.

**Integrated before November 2026?** Every entry from 4 November 2026 onwards applies
to you. Above all: **address ids issued before 13 November 2026 no longer work.**
Validate each saved address again and store the id returned.

### Upcoming - Breaking - on staging, not yet in production

| Change | Before | Now |
|---|---|---|
| Address validation: a city that is not the building's, e.g. a quarter (`Gasperich` for `2350`) | `fail` | `partial`, offering our address in its own city, with the `id` to use in a POQ. See [When there is no exact match](#a-quarter-as-the-city) |
| Address validation: which alternatives are offered, and in what order | up to 5 buildings in the postcode whose street begins with your street's first word, alphabetically, numbers ignored | the same street and number in another city first, then the same number with another suffix, then the nearest numbers, then streets containing every word of yours. Only the first of these that finds any |
| Address validation: how many alternatives | at most 5 | every building with your street and number (or its suffixes); at most 20 otherwise |
| Address validation: an empty `city` where the address is held in two cities of the postcode | `success` with one of the two | `partial` with both. Every other `success`, and its `id`, is unchanged |
| Address validation: a request without `provideAlternative` | read as `false`: no alternatives, so `fail` whenever there is no exact match | read as `true`, as MEF intends: alternatives are offered. Send `false` to keep the old answer |
| Address validation: `city` and `locality` | `city` described as optional | `city` must be present and is the commune of the postcode; a quarter goes in `locality`, which is accepted and not used |

### Upcoming - Additive - on staging, not yet in production

| Change | Before | Now |
|---|---|---|
| `GET /geographicSite` and `GET /geographicSite/{id}` | not served | list our datacenters as Billie `GeographicSite`s; a site's `id` is its building's address id. See [Datacenter sites](#datacenter-sites) |
| `GET /enni` | not served; your ENNI reference came from us outside the API | lists your own ENNIs with their reference, carrier, location and capacity. See [Your ENNIs](#your-ennis) |
| Connect-Ethernet as an EPL to one of our datacenters | Connect-Ethernet only as an Access E-Line, to your own ENNI | also an EPL (`urn:mef:lso:spec:cantata-sonata:epl:v0.1.0:*`) with a Subscriber UNI at each end, through POQ, Quote and Order, at the Access E-Line's price. See [EPL to a datacenter](#epl-to-a-datacenter) |
| Cross-connect | not sold | `CROSS-CONNECT`, an optional item of an EPL at its datacenter end, priced on your price list |
| `GET /productOffering`: `productConfigurationTypes` on `CONNECT-ETHERNET-*` and `CONNECT-ETHERNET-UNI` | absent | every product the offering can be quoted as, with its URN per endpoint. `productConfigurationType` is unchanged |
| `GET /productOffering`: a `CROSS-CONNECT` entry | absent | listed, `soldSeparately: false`, when your price list prices it |
| An Access E-Line refused for its ENNI reference | the message said what was wrong | the same code and `propertyPath`; the message also suggests an EPL to one of our datacenters |

### 21 December 2026 - Breaking

| Change | Before | Now |
|---|---|---|
| Four addresses are no longer our datacenters: 2 and 4 Rue Edmond Reuter, Contern (`696001053260100024`, `696001053260100025`); 4 Rue de l'Etang, Contern (`696001053260100027`); Findel Airport (`696001013600100001`) | answered green `On-Net` for every product, and quoted at your price list's datacenter price | qualified and priced like any other address. They are not listed by `GET /geographicSite`, and an EPL ending at one is refused with `422 referenceNotFound`. In effect on both environments: our address data is shared |

### 15 December 2026 - Breaking

| Change | Before | Now |
|---|---|---|
| A Connect-Ethernet `@type` of `ACCESS_ELINE` or `OPERATOR_UNI` | accepted as if it were the MEF URN | `422 invalidValue` on `productConfiguration/@type`; the message gives the URN to send for that endpoint |
| A contract term in a unit other than `calendarMonths` (quote `requestedQuoteItemTerm`, order `requestedItemTerm`) | the amount read as months whatever the unit: 36 `calendarDays` was priced as 36 months | `422 invalidValue` on `duration/units`. A term with no `units` is still read as months |
| `quoteLevel` of a firm quote in `unableToProvide` | the level you asked for, `firm` | absent, as MEF 80 asks of a firm quote in that state. `buyerRequestedQuoteLevel` is unchanged; a budgetary quote keeps `budgetary` |

### 15 December 2026 - Additive

| Change | Before | Now |
|---|---|---|
| The ENNI S-VLAN in Billie's spelling, `enniEp.ovcEndPointMap.EndPointMapFormE` | refused with `422 missingProperty`, as if no S-VLAN were named | accepted like `ovcEndPointMapFormE`. Sending both is `422 invalidValue` |
| Why a quote item is `unableToProvide` | `terminationError: []`, and the quote's `stateChange` reason read "Quote processing completed successfully." | one `terminationError` entry on each such item (`code` `otherIssue`, `propertyPath` to its POQ reference), and a `stateChange` reason naming the items |

### 30 November 2026 - Breaking

| Change | Before | Now |
|---|---|---|
| An Online-Business offering id on a `DIA` item, or an Online-Corporate one on a `BROADBAND` item | `422 invalidValue`, saying the id states the wrong number of rates | `422 referenceNotFound` on `productOffering.id`: the offering is not found as a product of that `@type` |
| An offering id we do not sell, sent with bandwidth envelopes that disagree with it | `422 invalidValue` (bandwidth mismatch) | `422 referenceNotFound` on `productOffering.id`; the envelopes are checked once the offering is found |

### 24 November 2026 - Breaking

| Change | Before | Now |
|---|---|---|
| `irUnits` not in MEF's upper-case spelling (`mbps`, `Mbps`, ...) | accepted; a quote or order then had to repeat the POQ's exact spelling | `422 invalidValue` on that `irUnits`: send `MBPS` (or `BPS`, `KBPS`, `GBPS`, `TBPS`) |
| `irUnits` on an Internet product's `ipUni` envelopes | not read: `irValue` was taken as Mbps whatever the unit | read: `1 GBPS` matches a 1000 Mbps offering, `1000 KBPS` does not |

### 20 November 2026 - Breaking

| Change | Before | Now |
|---|---|---|
| A firm quote item without `productOfferingQualificationItem` | accepted | `422 missingProperty`: name the POQ item, or request a budgetary quote |
| A quote item with no install location (`product.place`, or for an Access E-Line its UNI's) | accepted, priced at the standard price | `422 missingProperty` on `/quoteItem/{n}/product/place` |
| A quote item whose POQ item was `red` | priced, `approved.orderable` | `unableToProvide`, unpriced; the quote is `unableToProvide` and cannot be ordered |
| A quote naming a POQ item past its `guaranteedUntilDate` | accepted | `422 invalidValue`: qualify again |
| `buyerRequestedQuoteLevel: budgetary` | answered as a firm, orderable quote | `quoteLevel: budgetary`, `state: answered`; not orderable |
| `quoteLevel` of a firm quote | always `firmSubjectToFeasibilityCheck` | per item from its POQ item: `firm` for green, `firmSubjectToFeasibilityCheck` for yellow; the quote takes the lowest |
| `validationResult` when nothing matches | `noMatchingAddresses`, or `ambiguousAddresses` when alternatives were returned | Billie's values: `fail`, or `partial` when alternatives are returned |
| `bestMatchGeographicAddress` | your spelling of the address, with our id | our record of the building (e.g. `RUE DE L'ETANG`, `CONTERN`), with `id` and `href` |
| House number in a returned address | `streetNr` as one string (`12A`) | split into MEF's fields: `streetNr` `12`, `streetNrSuffix` `A`; a range `20-22` as `streetNr` and `streetNrLast` |
| Each `alternateGeographicAddress` | no `@type`; the address nested under `associatedGeographicAddress` | a `FieldedAddress` shaped like the best match, with `@type`, `id` and `href` |
| `submittedGeographicAddress` in the answer | rebuilt from the street, number, postcode, city and country only | your address returned as sent |
| Alternatives for a street named `Rue de ...`, `Rue du ...`, `Rue des ...` | none were found | found |
| A `country` other than Luxembourg | searched, and answered as no match | `422 invalidValue` on `country` |
| `"@type": "FormattedAddress"`, or a `MEFGeographicPoint` or `GeographicAddressLabel` without `associatedGeographicAddress` | `422 missingProperty` on `streetName` | `422 invalidValue` on `@type` |
| A submitted address with a `geographicSubAddress` (floor, flat) | ignored: the building was the best match | matched against the building's units: the unit as best match, or `partial` with the building and its units |
| A malformed `geographicSubAddress` (not an object, or `subUnit` not a list of objects) | ignored | `422 invalidValue` |
| An ENNI S-VLAN in a POQ answer | held for you, and refused to any later POQ, including your own | not held; each POQ is checked against the S-VLANs in use when you ask |
| An Access E-Line POQ that names no ENNI S-VLAN (`ovcEndPointMapFormE` absent or empty) | we chose a free one and returned it in `enniEp` | refused with `422 missingProperty` |
| `409 conflict` on POQ | returned when another request took the same S-VLAN at the same moment | no longer returned |

### 20 November 2026 - Additive

| Change | Before | Now |
|---|---|---|
| A budgetary quote without a POQ | not available (every quote was firm) | `buyerRequestedQuoteLevel: budgetary` needs no `productOfferingQualificationItem` |
| Retrieve an address by id | not served | [`GET /geographicAddress/{id}`](#retrieve-an-address) |
| `streetNrSuffix` and `streetNrLast` in a submitted address | ignored: `"streetNr": "12", "streetNrSuffix": "A"` was looked up as `12` | read: it is `12A` |
| A postcode with its country prefix (`L-1624`) | no match | matched as `1624` |
| Units (flats, offices, shops, technical rooms) | not available | returned by address validation with their own id, and accepted as the `place` of a POQ, Quote and Order and by `GET /geographicAddress/{id}` - see [Address validation](#address-validation) |

### 19 November 2026 - Additive

| Change | Before | Now |
|---|---|---|
| Product catalogue | the catalogue was supplied by Cegecom | [`GET /productOffering`](#product-catalogue) lists the offerings, terms and options you can quote, without prices |

### 17 November 2026 - Breaking

| Change | Before | Now |
|---|---|---|
| A POQ naming an address id we do not hold, including one in the old form | `500 internalError` | `422 referenceNotFound`, `propertyPath` pointing at the place's `id` |
| Address validation of a street written with an apostrophe or a hyphen (e.g. `Rue de l'Etang`) | often `noMatchingAddresses` | found |
| How a submitted street and city are compared | as normalised text | case, accents, apostrophe style, spaces and hyphens are ignored; a spelling that fits two different streets is answered `noMatchingAddresses` |
| House number letters (`4a`, `4A`) | compared with their case | compared without case |
| A POQ at one of Cegecom's datacenters | answered from the network data | `green`, reason `On-Net`, 40 business days |

<a id="changes-13-november-2026"></a>

### 13 November 2026 - Breaking

Each of these can change the answer to a request that was previously accepted.

| Change | Before | Now |
|---|---|---|
| Success status on `POST` POQ, Quote and Order | `200` | `201 Created` |
| A body that is not valid JSON, on Quote, Order and `rejectQuote` | `500` | `400 invalidBody` |
| Quote validity | 30 days, not enforced | 90 days; an order after `validFor.endDateTime` is refused |
| Installation interval | 45 or 90 `calendarDays` | 40 `businessDays` on POQ and Quote |
| A red POQ item | carried an interval and `subjectToFeasibilityCheck: true` | no interval, `false`, and a reason asking you to contact us |
| ENNI capacity | a request above the handover's capacity was answered `yellow` | not checked |
| `productOffering.id` on a Quote item | could be omitted where a `productSpecification` was named | required on every Quote and Order item |
| The UNI's offering id | any value accepted | must be `CONNECT-ETHERNET-UNI` |
| Access E-Lines per UNI | not limited | exactly one, and no UNI without one, on Quote and Order |
| Class of service | any name accepted | `Basic` only |
| A create or decline that could not be stored | could still answer success | `500`, and nothing is created or changed |
| The address id | in the form `000000000048#000000000000` | in the form `696001016240100010`. An id in the old form is not recognised: validate the address again and use the id returned |

### 9 November 2026 - Additive

| Change | Before | Now |
|---|---|---|
| IPv4 prefixes on Broadband and Online-Corporate | not selectable | optional `wanIpv4Prefix` (omitted means `/30`, and the answers state it) and `lanIpv4Prefix` (omitted means none), on POQ, Quote and Order. See [IPv4 prefix options](#ipv4-prefix-options) |

### 4 November 2026 - Breaking

| Change | Before | Now |
|---|---|---|
| The product on a Quote or an Order | partly compared with what it references | must match the linked POQ item, and an order also its quote: configuration, offering, location and existing-product relationships. Optional fields must agree in presence and value. A mismatch is `422 invalidValue` with `propertyPath` naming the field |

---

*Questions, or behaviour that differs in your environment? Raise it with your
Cegecom integration contact, including the endpoint, HTTP status and resource id.
Do not include your API key.*
