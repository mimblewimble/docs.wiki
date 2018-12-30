# WORK IN PROGRESS
This document provides general information to exchanges that are considering listing Grin.

# Table of contents
- [General info](#general-info)
  * [What is Grin?](#what-is-grin)
  * [Current status](#current-status)
    + [Mainnet release](#mainnet-release)
    + [Roadmap](#roadmap)
  * [Contact info](#contact-info)
  * [What is the legal entity?](#what-is-the-legal-entity)
  * [Who is the project founder?](#who-is-the-project-founder)
  * [How is the project funded?](#how-is-the-project-funded)
  * [What about](#what-about)
    + [ICO?](#ico)
    + [Airdrops?](#airdrops)
    + [Pre-mine?](#pre-mine)
    + [Founder's rewards?](#founder-s-rewards)
    + [Development company?](#development-company)
    + [CEO?](#ceo)
    + [Advisors?](#advisors)
  * [How many key contributors etc. What type of roles, show github links.](#how-many-key-contributors-etc-what-type-of-roles--show-github-links)
- [Technical](#technical)
  * [Protocol overview](#protocol-overview)
  * [Proof of Work](#proof-of-work)
  * [Block explorers](#block-explorers)
  * [Scheduled hard forks](#scheduled-hard-forks)
  * [Security audits](#security-audits)
  * [Practical integration details](#practical-integration-details)
    + [Recommended amount of confirmations](#recommended-amount-of-confirmations)
  * [API Documentation](#api-documentation)
- [Economics](#economics)
  * [Decimals supported](#decimals-supported)
  * [Emission rate](#emission-rate)
  * [Current supply](#current-supply)
  * [Total supply](#total-supply)
  * [Token distribution plan](#token-distribution-plan)
    + [Locked or partially locked tokens](#locked-or-partially-locked-tokens)
    + [Private sales](#private-sales)
    + [Token buybacks](#token-buybacks)
  * [Valuation](#valuation)
    + [Projected token price](#projected-token-price)
    + [Projected marketcap](#projected-marketcap)
    + [Planned efforts to make the value of the token increase](#planned-efforts-to-make-the-value-of-the-token-increase)
- [Governance](#governance)
  * [Token voting rights](#token-voting-rights)
- [Community](#community)
- [Exchange related integration](#exchange-related-integration)
  * [Listing details](#listing-details)
    + [Currency Symbol](#currency-symbol)
    + [Project Logo](#project-logo)
- [Legal](#legal)
  * [License](#license)
  * [Legal disclaimer](#legal-disclaimer)
  * [Law firms engaged](#law-firms-engaged)
  * [Financial auditors engaged](#financial-auditors-engaged)


# General info

## What is Grin?

## Current status

### Mainnet release

### Roadmap

### Website

https://grin-tech.org/

### Whitepaper

Original MimbleWimble whitepaper: https://download.wpsoftware.net/bitcoin/wizardry/mimblewimble.txt

Andrew Poelstra's MimbleWimble whitepaper: https://download.wpsoftware.net/bitcoin/wizardry/mimblewimble.pdf

### Github repos

https://github.com/mimblewimble/grin

https://github.com/mimblewimble/grin-miner

https://github.com/mimblewimble/grin-pm

and many more in the [mimblewimble](https://github.com/mimblewimble) github org.

### Contact info

https://gitter.im/grin_community/

https://www.grin-forum.org/

TODO: Add Grin council contact info? Twitter? Emails?

## What is the legal entity?

## Who is the project founder?

## How is the project funded?

We rely solely on donations to keep working on the project. See https://grin-tech.org/funding

## What about 

### ICO?

No ICO.

### Airdrops?

No airdrop.

### Pre-mine?

No premine.

### Founder's rewards?

No founder's reward.

### Development company?

Grin is mostly backed by individuals volunteering their time to the project. While companies are more than welcome to provide resources and participate in Grin's development, no single company is meant to influence the decision making process which is based on meritocracy.

### CEO?

No CEO.

### Advisors?

## How many key contributors etc. What type of roles, show github links.


# Technical

## Protocol overview

1. Basic Features: Transaction model: is it similar to UTXO in Bitcoin or Account in ETH?
1. Block time?
1. How is consensus achieved?
1. Is it possible to generate orphan blocks?
1. Confirmation for a transaction
1. Are failed txs included in block and the fee of tx be spent?
1. Are smart contracts supported?
1. Support for mutiple kinds of coins on one blockchain? (waves for example)
1. How many transaction types?
1. Any bonus, interest offered? if any, pls offer a **detailed** document
1. how are tx fees calculated?
1. Do you need to register an account?
1. What's the Block structure
1. What's the transaction structure
1. What's the Coinbase Maturity
1. Is Multi-sig supported?

## Proof of Work

Dual PoW based on Cuckoo Cycle.

## Block explorers

https://grinscan.net/

## Scheduled hard forks

Every six months for the first two years.

## Security audits

The [crowdfunding campaign](https://grin-tech.org/sec_audit) for the security audit is finalized. A company has been found to carry out the audit and they are meant to start on it soon. More details to be added soon. At the same time, Jean-Philippe Aumasson volunteered to do an independent security audit (read his report [here](https://grin-tech.org/audits/jpa-audit-report.html)).

## Practical integration details

### Recommended amount of confirmations

## API Documentation
* Detailed documentation
  https://github.com/mimblewimble/grin/tree/master/doc/api
* Invocations and responses
* Protocol: RPC? HTTP?
* Demo for interacting using Node APIs
 


# Economics

## Decimals supported

## Emission rate

1 grin per second forever. Each block contains a 60 grins reward and the block confirmation time is targetted at 1 minute per block.

## Current supply
Ownership and distribution

## Total supply

## Token distribution plan

There is **no token distribution plan** beyond the coinbase reward to the miner that mines a valid block.

### Locked or partially locked tokens

### Private sales

### Token buybacks

## Valuation

### Projected token price
We have no projected token price.

### Projected marketcap 
We have no market cap projections.

### Planned efforts to make the value of the token increase
We have no plans to increase the value of the token. We do however make continuous updates to the Grin protocol and the supporting tools and services, which in turn may affect demand.



# Governance

## Token voting rights

# Community

List of community projects


# Exchange related integration

1. How to set up a node
   1. Hardware requirements
   2. Steps to set up a mainnet (docker preferred)
2. How to build a transaction and signing it offline.
   1. Transaction structure
   2. Broadcasting a signed transaction
   3. Instructions for how to interact with wallet or node with the private keys stored separately.
3. Address
   1. How to generate large amount of addresses
   2. Validating an address
   3. Demonstrations
   4. Mapping such that: 256bit private key -> public key -> address

## Listing details

### Currency Symbol

### Project Logo

# Legal

## License

## Legal disclaimer

## Law firms engaged

## Financial auditors engaged

