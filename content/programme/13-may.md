---
title: "13 May"
description: "13 May 2027: a visit to companies or the Project Dissemination Day at Tabakalera, then an optional guided visit and dinner at a traditional cider house."  # the text under the title in search results (written for the launch, December 2026)
# A frame of the round tables with the views of Bilbao behind, from the organisers' video (November 2026; _originals/dissemination-day.mp4)
header_image: "images/round-tables-bilbao.jpg"
weight: 3
weekday: "Thursday"
# No headline ("Activities at other venues" was removed in November 2026, as asked): nothing under the day's name, here, on the programme or on the home
parts: ["Morning", "Afternoon"]
layout: day
menus:
  main:
    parent: programme
morning:
  intro: "Two options to choose from."
  options:
    - title: "Visit to Companies"
      stack: true  # one company per row, the box as tall as the other option (layouts/day.html)
      # The companies will be published later (asked in December 2026): while `centres_soon` is set, the list below is not shown, only the option's title, the box left empty as tall as the other option (a text there can be given instead of true; none, as asked). Delete the line to show the companies again (HIDDEN.md).
      centres_soon: true
      # The companies to visit, from the organisers (November 2026), in place of the 2026 list: name, a link to its website (`url`), its logo (`logo`, from its own website, November 2026) and where it is (`location`, from the address on its own website), made monochrome in UNEVOC azure with no background (the darkest colour solid, the other paler), as the schools on 11 May
      centres:
        - name: "Viralgen"
          url: "https://viralgen.com/"
          logo: "images/logo-company-viralgen.png"
          location: "Donostia, Gipuzkoa"
        - name: "Irizar e-mobility"
          url: "https://irizar-emobility.com/eu/"
          logo: "images/logo-company-irizar.svg"
          location: "Aduna, Gipuzkoa"
        - name: "Createch Medical"
          url: "https://www.createchmedical.com/es/"
          logo: "images/logo-company-createch.png"
          location: "Mendaro, Gipuzkoa"
        - name: "Danobat Group"
          url: "https://www.danobat.com/en"
          logo: "images/logo-company-danobat.svg"
          location: "Elgoibar, Gipuzkoa"
    - title: "Project Dissemination Day"
      location: "Tabakalera"  # where it takes place, shown under the title
      location_url: "https://www.google.com/maps/search/?api=1&query=Tabakalera%2C%20Donostia"  # its place on Google Maps
      # An ambient loop of the round tables (from the same video as the header), with a frame of it as its poster
      video: "videos/dissemination-day.mp4"
      image: "images/dissemination-day-poster.jpg"
      alt: "Participants talking at round tables in a large glass hall"
      sessions:
        - time: "9.00-9.30"
          break: "registration"
          title: "Registration"
        - time: "9.30-9.50"
          title: "Welcome"
        - time: "9.50-11.00"
          title: "Round tables"
        - time: "11.00-11.30"
          break: "coffee"
          title: "Networking coffee"
        - time: "11.30-13.00"
          title: "Round tables"
        - time: "13.00-13.15"
          title: "Award ceremony: Student Hub Skills Competition"
        # The welcome and the closing name no speaker (removed in November 2026, as asked)
        - time: "13.15-13.30"
          title: "Closing"
# The lunch band after the morning: `lunch` is its time, `lunch_title` its name (Lunch when empty).
lunch: "13.30-14.30"
lunch_title: "Networking lunch"
afternoon:
  eyebrow: "Optional"
  title: "Guided visit and dinner at a traditional cider house"
  # Photo: Clay Banks on Unsplash, resized from clay-banks-fXMeR5JSJ3E-unsplash.jpg
  images:
    - image: "images/cider-house.jpg"
      alt: "A heap of red and green apples for cider"
---
