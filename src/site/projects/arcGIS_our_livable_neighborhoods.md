---
layout: layouts/layout-project.html
title: Mapping Our Most Livable Neighborhoods
description: A personalized livability map of Portland-Vancouver Metro neighborhoods
icon: home_pin
topics: ["ArcGIS Pro", "spatial analysis", "GIS"]
date: 2026-12-03
---
## The problem

In an unfamiliar region, finding the ideal neighborhood to buy a home in can be hard. Real estate sites like Zillow present home buyers with a generic Walk Score that may or may not match what a household actually needs. The "walkability" of a neighborhood shouldn't be reduced to a generic number that applies to everyone. Every household has its own daily rituals, third places and leisure activities that each individual enjoys.

In my household, we value proximity to the following: 
- independent grocery stores, bakeries, restaurants. 
- breweries, coffee roasters, records stores
- parks and pet stores 

The problem is finding the ideal neighborhood that meets all of our needs, using our own list of amenities instead of a one-size-fits-all approach.

## The data

I started with the neighborhood associations from the Portland Metro region, including Clark County, WA. The amenity data came from a mix of sources including OpenStreetMap, geocoded personal spreadsheets, Clark GIS and Oregon Metro RLIS. 

## The methodology

In ArcGIS Pro, I used geoprocessing tools to perform my analysis:  

1. I used the Buffer tool to add a quarter mile buffer around each neighborhood polygon. This ensures that amenities that are across the street or around the block from a neighborhood still count.
2.  I normalized the data and divided each neighborhood's amenity count by its area in square miles, so that large neighborhoods wouldn't win based on their size alone. 
3. I used Calculate Composite Index to combine all the amenity categories into a single livability score. I gave amenities like grocery stores and parks more weight because we consider them more like daily essentials.
4. I kept the top 42 neighborhoods and dissolved them into 6 distinct regions: Beaverton, Fifth Quadrant, Northeast, Southeast, Vancouver, and West Willamette. 

## The result

The final map layout shades the top 42 neighborhoods by their Livability score and labels each one with its rank. I also set out to turn this into a board game inspired by the classic game, Risk, hence the 6 regions and 42 territories.

The darker neighborhoods have higher rankings while the lighter neighborhoods have lower rankings. 

[![My final map layout of our top 42 neighborhoods in the Portland Metro region](/assets/GISMapLayout.jpg)](/assets/GISMapLayout.jpg)

Our top neighborhoods were Buckman (SE), Vernon(NE) and Hosford-Abernethy(SE).

- **Buckman** sits south of E Burnside St., west of SE 28th St., north of SE Hawthorne Blvd. and east of the Willamette River. Some of our favorite spots here include Wayfinder Beer, Revolution Hall (for concerts and the rooftop bar), and Dos Hermanos Cafe. 

- **Vernon** is in the Northeast and is close to spots like the Tin Shed Garden Cafe, Pine State Biscuits and Great Notion Brewing. 

- **Hosford-Abernethy** is in the Southeast (directly south of the Buckman neighborhood) and extends south to SE Powell Blvd and east to 29th Avenue. You can find one of the best sandwiches in Portland at Baker's Mark on SE Division & SE 12th Avenue. We also love Baerlic Brewery on SE Sherman St. This neighborhood also encompasses the OMSI (Oregon Museum of Science and Industry). 

I was also pleasantly surprised to see two Vancouver neighborhoods, **Arnada** (#6) and **Esther Short** (#7), in our top 10. Arnada is north of downtown Vancouver and sits east of Main St. and west of Interstate 5. It features Bleu Door Bakery, Vice Beer - Uptown, and two record stores: 1709 Records and Everybody's Music. 

## Next steps

I'd eventually like to make this into a board game by modifying the layout slightly in order to get regions that connect similarly to the continental regions on a Risk game board. I'd also like to re-run the analysis with updated datasets, since some of the data for things like restaurants may have been outdated. 

## Alternate map 

This map shows the combined indices from each member of our household. Person 1 is blue, Person 2 is red and Dog 1 is yellow. I used "Multiply" for the layer blend so darker neighborhood regions are where the combined indices were highest.
[![Combined index map](/assets/CombinedIndexLayout.jpg)](/assets/CombinedIndexLayout.jpg)

