![objects](figures/logo.png)

# Foundation

The [Metaverse Standards Forum](https://metaverse-standards.org) plays a central role in coordinating efforts around Metaverse standards, enabling the integration of requirements from SDOs, companies, and end users. The [MSF Core Introduction](https://metaverse-standards.org/#slides) contains the following statement on the first slide, which has not changed in recent years:

> The metaverse combines the **connectivity of the Web** with the **immersiveness** of **spatial computing**

The [3D Web Interoperability WG](https://metaverse-standards.org/domain-groups/3d-web-interoperability/) was established as part of the expanding list of [Active Domain Groups](https://metaverse-standards.org/domain-groups/) to help realize an open metaverse built on the open web platform.

Five coordinated projects were launched, starting with one focused on linking virtual experiences and their data.

> 1. Mechanisms to link and reference virtual worlds and parts thereof

In 2025, a initial blog post highlighted early outcomes of this project. 

Following the successful MSF WG reorganization, the topic has been subsumed under the new [Spatial Computing WG](https://metaverse-standards.org/domain-groups/spatial-computing/) and it was decided that the Web of Worlds would become the first overarching [subgroup of the Spatial Computing WG](https://portal.metaverse-standards.org/wg/Web_Of_Worlds/workgroup).

## MSF Blog Posts

### Initial web of worlds Post, Q2 2025

[Linked Spatial Experiences: The Web of Worlds](https://metaverse-standards.org/news/blog/linked-spatial-experiences-the-web-of-worlds/)

### Latest Post Announcing the White Paper Availability, Q2 2026

[White Paper Availability](https://metaverse-standards.org/news/blog/announcing-the-web-of-worlds-whitepaper-a-concrete-path-to-the-open-metaverse/)

## Ongoing Slide set update

[MSF Project slides](https://docs.google.com/presentation/d/e/2PACX-1vQ5SIlRAXfPKX7lIg_mtdRg7Id9MHaaD_eMnNinKmav41eoowTZtVDJq_KN4699LxaSKQLBJekRi9lj/pub?start=false&loop=false&delayms=3000)

## MSF White Paper, 2026-03-31  

[The Web of Worlds (WoW) Whitepaper](https://webofworlds.github.io/initial_MSF_Whitepaper)

## Core Principles from the white paper 

![objects](figures/wow-demo.png)

We envision a novel and open architecture that builds upon OWP principles and standards, yet provides new, simplified, and direct solutions for virtual world consumers and producers.

![objects](https://webofworlds.github.io/WoWAPI/specification/figures/wow.svg)

### The Spatial Worlds
The world is not a single data state or document, but several persistent aspects that are linked with each other and can be accessed via the same API endpoint.

* Web-applications to deliver a spatial experience on a new or known physical device 
* Users to handle active and passive aspects 
* Views to expose a viewing pose or camera to the consumer  
* Portals stores links to external and independent world instance  
* Spatial Composition Graph hieratical structure to manage any number of spatial assets links

### The User Manifest
Users must be able to move between virtual worlds, carrying with them their digital identity, with full control over how their data is used, when it is used, and how much of it is shared. 

It is envisioned to use existing technology and standards that will provide the security (including anonymity), interoperability and transportability required for a User to carry and use their data safely with Virtual Worlds.

* User Digital Wallet
* User Manifest
* Decentralized Storage
 
### The Spatial Asset

Our objective is not to introduce or create a new data format, but rather to leverage existing **standards as spatial assets within the virtual world**. The RFC2077 standard and its associated model content registrations have formed a robust foundation on the existing web for many years. We anticipate that the USD-, GLTF-, and X3D-families of formats, which are already registered, will play a crucial role in various use cases. What is significant here is that we not only transfer and provide data using HTTP/S, but we also aim to utilize generic and harmonized DID resolvers to facilitate Asset links within wallets and related structures  

# Proposed and refined architectural design 

![objects](https://webofworlds.github.io/WoWAPI/specification/figures/architecture.svg)

![objects](https://webofworlds.github.io/WoWAPI/specification/figures/objects.svg)

## Service API specification

[API specification](https://webofworlds.github.io/WoWAPI)

# Implementations

## Open Spatial World API

| Name | License | Level | Spatial Asset Formats | Status |
| --- | --- | --- | --- | --- | 
| [simpleWorld](https://github.com/WebOfWorlds/simpleWorlds) | Apache-2.0 | 5  | gltf-binary, gltf+json, x3d+xml | alpha preview |
| [threedy.io](https://www.threedy.io) | Commercial | 5 | e57, gltf-binary, gltf+json, JT, step, step+xml, step+zip, step-xml+zip, step-xml+zip, vnd.usda, vnd.usdz+zip, x3d-vrml, x3d+fastinfoset, x3d+xml, las | beta | 
| [Open-Spatial-Lab](https://github.com/grigb/open-spatial-lab) | Apache-2.0 | 5  | gltf-binary |
| CesiumWrapper | Free | 2 |
| UnrealWrapper | Free | 2 |
| UnityWrapper | Free | 2 |

## Open Spatial Asset API

| Name | License | Spatial Asset Formats | Status |
| --- | --- | --- | --- | 
| [RapidPipeline](https://rapidpipeline.com) | Commercial | gltf-binary, gltf+json, vnd.usda, vnd.usdz+zip, x3d+xml |  |
| Sketchfab | Commercial | gltf-binary, gltf+json, vnd.usda, vnd.usdz+zip | |

# Outreach events 2026

- SIGGRPH 2026, MSF BoF
  - Web of Worlds Talk [Slides with demo videos](https://docs.google.com/presentation/d/e/2PACX-1vRZ4VwFoxtytn3cTv7QJkwze6ptBC-TrFego-96t1mJNLtIpeHA7wbBaEShcjWE4oGysYUdmGyx6xI1/pub?start=false&loop=false&delayms=3000) [Video](https://www.youtube.com/watch?v=N2_lb77gKQ8)
    - Web3D consortium, Threedy   
- IEEE ISMAR 2026, [XWORLDS' Workshop](https://websites.fraunhofer.de/xworlds26/), Bari, Italy, 5-9 Oct.
  - The Web of Worlds – Towards a Referential Architecture for Open Spatial Worlds
    - Fraunhofer, DFI, Web3D, Portable Kingdom, Threedy
- Web3D 2026, Doha, Qatar, 13-15 Oct.
  - Web of worlds Workshop, 90 minutes
    - Web3D consortium, Threedy
- W3C TPAC Breakout Session, Dublin, Oct 26-30 co-organized by W3C and Forum
  - [Unleashing a Spatial Web: Mapping W3C Standards to Support a Web of Worlds](https://www.w3.org/events/meetings/437890c5-8be3-44d2-b5e8-d8cd2a69d847/)
    - Samsung, Threedy
- UnitedXR, 7-9 DECEMBER 2026, Brussels, Beklgium:
  -  [European Leadership in Global Initiatives](https://unitedxr.eu/2026-agenda#talk=2749))
     - MSF, FH Erfurt, Portable Kingdom     

# Call for action 

Get involved in the development of the next web-scale and open architecture. 

[MSF working group](https://portal.metaverse-standards.org/wg/Web_Of_Worlds/workgroup)
