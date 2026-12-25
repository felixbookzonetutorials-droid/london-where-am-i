# Where am I, London

A hands-free London area announcer for drivers. Open the page on a phone, press **Start driving**, and it speaks each new area as you drive into it ("Now entering Soho, W1F"). It shows the area, postcode district, borough, distance from Charing Cross and nearest landmark in large text. The **Where am I?** button reads out the full answer.

It also shows how far you are from **home** (set by postcode or "I'm at home now"; kept on the phone only), up to three landmarks with distance and direction, and listens as soon as you press Start ("Where am I?", "How far from home?", "What's near me?").

Area data and about 1,150 landmarks are built into `index.html`, so it works offline. With a connection it also looks up hospitals, stadiums, parks, museums, places of worship and similar from OpenStreetMap (Overpass API), one request for each new square of about a mile, and remembers them.

Data: area names, stations and landmarks © OpenStreetMap contributors (ODbL); postcode district boundaries from missinglink/uk-postcode-polygons; borough boundaries from radoi90/housequest-data; station locations from oobrien/vis.
