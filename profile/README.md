# Better Places Lab

We bring complex data together into tools and research for the public good:
better information, better decisions, better places.

The Better Places Lab is a research group at Te Pare School of Architecture and Planning,
in the Faculty of Engineering and Design, Waipapa Taumata Rau | University of Auckland.
Its director is Dr Tim Welch.

Lab website: [betterplaces.auckland.ac.nz](https://www.betterplaces.auckland.ac.nz/)

## What we make

**ALTO, the Aotearoa Long-term Tree Observatory.**
A tree-by-tree record of Auckland, Wellington and Christchurch, built from LiDAR surveys and aerial photographs.
Each tree has a permanent number and its measurements, with where each comes from.
In Auckland each tree also links to the council and other records that describe it;
in Wellington and Christchurch the councils' records are shown as published, not yet linked to trees.
[alto.org.nz](https://alto.org.nz) · code and methods: [betterplaces/alto](https://github.com/betterplaces/alto)
· [ALTO's charter](https://github.com/betterplaces/alto/blob/main/CHARTER.md)

**KYTE, Know Your Tree Explorer.**
ALTO's phone app. It finds the trees near you and opens the ALTO record for the one you walk up to.
You can send a photo or a measurement, add a tree the map has missed, or tell us one has gone.
A reviewer accepts each visit before it appears in ALTO, and ALTO doesn't show who sent it.
[alto.org.nz/kyte](https://alto.org.nz/kyte/), and a free app for iPhone and iPad
on the [App Store](https://apps.apple.com/app/kyte-know-your-tree-explorer/id6842744425).
KYTE's code isn't public yet.

**TEAM, the Transport Equity and Access Model.**
Who in twenty New Zealand cities and towns can reach everyday services and jobs without a car,
who can't, and what would change that.
[team.tfwelch.com](https://team.tfwelch.com) · code and method:
[betterplaces/transport-equity-access-model](https://github.com/betterplaces/transport-equity-access-model)

**SPAN, Spending Priorities for Active Networks.**
Ranks possible new cycling links in Auckland and puts them in a build order for a goal and a budget.
[span.tfwelch.com](https://span.tfwelch.com) · code and method:
[squirmen/spending-priorities-active-networks](https://github.com/squirmen/spending-priorities-active-networks)

**PULSE.**
Walking, cycling and public transport in Auckland on one map.
Each figure shows where it came from: a sensor count, a model estimate, a live feed or the timetable.
[pulse.tfwelch.com](https://pulse.tfwelch.com)

More of the lab's work, including MATE, STAND and SHADE, is on the
[lab website](https://www.betterplaces.auckland.ac.nz/).

## Open data and open software

Our tools are free to use, and most of their code is public.
Some data is licensed from partners, so it stays with them.

- **Code** in this organisation's public repositories is under the MIT License.
  Each repository's `LICENSE` file is the one that applies.
- **ALTO's own data and documents** are under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/):
  use them for any purpose, including commercial use, with credit.
  How to credit ALTO is on [Using ALTO's data](https://alto.org.nz/terms.html).
- **Other people's data keeps its own terms.**
  Council records, OpenStreetMap (ODbL 1.0), iNaturalist observations, New Zealand Tree Register records
  and other sources are used under their providers' terms,
  and each one is credited, with a link to the original where one exists.
  ALTO lists every source on [Sources and credits](https://alto.org.nz/credits.html).
  TEAM's inputs and outputs stay under their providers' terms, as its
  [data sources](https://github.com/betterplaces/transport-equity-access-model/blob/main/docs/data-sources.md) page sets out.
- **Deposits.** ALTO's data deposits go on [Zenodo](https://zenodo.org), each with a DOI.
  Releases 6.4 and [6.5](https://doi.org/10.5281/zenodo.25375627) are there now, and later releases and code snapshots will follow.
- **ALTO's charter** sets out our commitments for ALTO on openness, Māori data and the long term.
  It is kept in the ALTO repository, so every change to it is public and dated:
  [CHARTER.md](https://github.com/betterplaces/alto/blob/main/CHARTER.md).

The Better Places Lab name and logo are not covered by these licences.

## Research infrastructure

- **Computing.** ALTO's data builds and web hosting run on the Nectar Research Cloud,
  through the University of Auckland's Centre for eResearch.
  Larger model runs use GPU time from the Centre for eResearch.
- **Backups.** Copies of ALTO's data are kept on the University's Research Drive.
- **Public data.** Most of what we build starts from public data:
  LiDAR, aerial photographs and elevation from Toitū Te Whenua LINZ,
  council tree registers and plans, Stats NZ's census and boundaries,
  and OpenStreetMap. We credit each source where we use it.
- **Code.** GitHub, in this organisation; SPAN's code is still under squirmen.

## Contact

Corrections, questions and data offers are welcome.
Email [t.welch@auckland.ac.nz](mailto:t.welch@auckland.ac.nz), or open an issue on the repository concerned.
