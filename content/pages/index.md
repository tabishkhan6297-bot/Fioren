---
title: Home
slug: /
type: PageLayout
sections:
  - type: GenericSection
    title:
      text: The Hijab Company
      color: text-dark
      type: TitleBlock
    subtitle: Premium hijabs and modest essentials crafted for everyday elegance.
    text: >
      Discover breathable chiffon, buttery-soft jersey, and curated bundles designed
      for Pakistan’s climate. Thoughtfully packaged, easy to style, and delivered nationwide.
    actions:
      - label: Shop New Arrivals
        altText: Shop new arrivals
        url: /#new-arrivals
        showIcon: false
        icon: arrowRight
        iconPosition: right
        style: primary
        elementId: ''
        type: Button
      - label: Explore Collections
        altText: Explore collections
        url: /#collections
        showIcon: false
        icon: arrowRight
        iconPosition: right
        style: secondary
        elementId: ''
        type: Button
    media:
      url: /images/main-hero.jpg
      altText: Model wearing a neutral-toned hijab
      elementId: ''
      type: ImageBlock
    badge:
      label: Pakistan’s favorite hijab brand
      color: text-primary
      type: Badge
    elementId: hero
    colors: bg-light-fg-dark
    styles:
      self:
        alignItems: center
        flexDirection: row
        padding:
          - pt-16
          - pl-16
          - pb-16
          - pr-16
  - type: FeaturedItemsSection
    title:
      text: Shop by Fabric
      color: text-dark
      styles:
        self:
          textAlign: center
      type: TitleBlock
    subtitle: Find the perfect texture for every occasion.
    items:
      - type: FeaturedItem
        title: Premium Chiffon
        subtitle: Lightweight and breathable for day-long wear.
        text: >-
          Matte finishes, secure drape, and a curated palette designed for everyday polish.
        actions:
          - label: Shop chiffon
            altText: Shop premium chiffon
            url: /#chiffon
            showIcon: false
            icon: arrowRight
            iconPosition: right
            style: primary
            elementId: ''
            type: Link
        elementId: null
        colors: bg-neutralAlt-fg-dark
        styles:
          self:
            padding:
              - pt-8
              - pl-8
              - pb-8
              - pr-8
            borderRadius: x-large
            flexDirection: col
            textAlign: left
        image:
          type: ImageBlock
          altText: Premium chiffon swatch
          elementId: ''
          url: /images/abstract-feature1.svg
      - type: FeaturedItem
        title: Crinkle Chiffon
        subtitle: Textured, effortless styling with no pins.
        text: >-
          Soft micro-pleats give you volume and movement without the fuss.
        actions:
          - label: Shop crinkle
            altText: Shop crinkle chiffon
            url: /#crinkle
            showIcon: false
            icon: arrowRight
            iconPosition: right
            style: primary
            elementId: ''
            type: Link
        elementId: null
        colors: bg-neutralAlt-fg-dark
        styles:
          self:
            padding:
              - pt-8
              - pl-8
              - pb-8
              - pr-8
            borderRadius: x-large
            flexDirection: col
            textAlign: left
        image:
          type: ImageBlock
          altText: Crinkle chiffon swatch
          elementId: ''
          url: /images/abstract-feature2.svg
      - type: FeaturedItem
        title: Jersey Essentials
        subtitle: Buttery-soft stretch for on-the-go comfort.
        text: >-
          Slip-on ease, no slipping, and perfect for travel or prayer.
        actions:
          - label: Shop jersey
            altText: Shop jersey essentials
            url: /#jersey
            showIcon: false
            icon: arrowRight
            iconPosition: right
            style: primary
            elementId: ''
            type: Link
        elementId: null
        colors: bg-neutralAlt-fg-dark
        styles:
          self:
            padding:
              - pt-8
              - pl-8
              - pb-8
              - pr-8
            borderRadius: x-large
            flexDirection: col
            textAlign: left
        image:
          type: ImageBlock
          altText: Jersey fabric swatch
          elementId: ''
          url: /images/abstract-feature3.svg
    actions: []
    badge:
      label: Curated fabrics
      color: text-primary
      styles:
        self:
          textAlign: center
      type: Badge
    elementId: collections
    variant: three-col-grid
    colors: bg-neutral-fg-dark
    styles:
      self:
        padding:
          - pb-16
          - pt-16
          - pl-16
          - pr-16
        justifyContent: center
      subtitle:
        textAlign: center
  - type: ImageGallerySection
    title:
      text: Signature Shades
      color: text-dark
      styles:
        self:
          textAlign: center
      type: TitleBlock
    subtitle: Our best-selling neutrals, warm tones, and everyday classics.
    images:
      - url: /images/hero.svg
        altText: Signature shade one
        type: ImageBlock
      - url: /images/hero2.svg
        altText: Signature shade two
        type: ImageBlock
      - url: /images/hero3.svg
        altText: Signature shade three
        type: ImageBlock
      - url: /images/abstract-feature1.svg
        altText: Signature shade four
        type: ImageBlock
      - url: /images/abstract-feature2.svg
        altText: Signature shade five
        type: ImageBlock
      - url: /images/abstract-feature3.svg
        altText: Signature shade six
        type: ImageBlock
    motion: static
    colors: bg-light-fg-dark
    styles:
      self:
        padding:
          - pb-16
          - pt-16
          - pl-16
          - pr-16
        justifyContent: center
      subtitle:
        textAlign: center
  - type: FeaturedItemsSection
    title:
      text: Best Sellers
      color: text-dark
      styles:
        self:
          textAlign: center
      type: TitleBlock
    subtitle: Customer favorites that sell out fast.
    items:
      - type: FeaturedItem
        title: Sandstone Chiffon
        subtitle: PKR 1,250
        text: >-
          A lightweight neutral with a soft matte finish for effortless styling.
        actions:
          - label: Add to cart
            altText: Add Sandstone Chiffon to cart
            url: /#new-arrivals
            showIcon: false
            icon: arrowRight
            iconPosition: right
            style: primary
            elementId: ''
            type: Button
        elementId: null
        colors: bg-light-fg-dark
        styles:
          self:
            padding:
              - pt-8
              - pl-8
              - pb-8
              - pr-8
            borderRadius: large
            flexDirection: col
            textAlign: left
            borderColor: border-neutral
            borderStyle: solid
            borderWidth: 1
        image:
          type: ImageBlock
          altText: Sandstone chiffon hijab
          elementId: ''
          url: /images/main-hero.jpg
      - type: FeaturedItem
        title: Blush Crinkle
        subtitle: PKR 1,350
        text: >-
          Textured crinkle chiffon in a soft rosy hue for special occasions.
        actions:
          - label: Add to cart
            altText: Add Blush Crinkle to cart
            url: /#new-arrivals
            showIcon: false
            icon: arrowRight
            iconPosition: right
            style: primary
            elementId: ''
            type: Button
        elementId: null
        colors: bg-light-fg-dark
        styles:
          self:
            padding:
              - pt-8
              - pl-8
              - pb-8
              - pr-8
            borderRadius: large
            flexDirection: col
            textAlign: left
            borderColor: border-neutral
            borderStyle: solid
            borderWidth: 1
        image:
          type: ImageBlock
          altText: Blush crinkle chiffon hijab
          elementId: ''
          url: /images/hero2.svg
      - type: FeaturedItem
        title: Cocoa Jersey
        subtitle: PKR 1,100
        text: >-
          Ultra-soft jersey that stays in place all day with a rich cocoa tone.
        actions:
          - label: Add to cart
            altText: Add Cocoa Jersey to cart
            url: /#new-arrivals
            showIcon: false
            icon: arrowRight
            iconPosition: right
            style: primary
            elementId: ''
            type: Button
        elementId: null
        colors: bg-light-fg-dark
        styles:
          self:
            padding:
              - pt-8
              - pl-8
              - pb-8
              - pr-8
            borderRadius: large
            flexDirection: col
            textAlign: left
            borderColor: border-neutral
            borderStyle: solid
            borderWidth: 1
        image:
          type: ImageBlock
          altText: Cocoa jersey hijab
          elementId: ''
          url: /images/hero3.svg
    actions:
      - label: View all best sellers
        altText: View all best sellers
        url: /#new-arrivals
        showIcon: false
        icon: arrowRight
        iconPosition: right
        style: secondary
        elementId: ''
        type: Button
    badge:
      label: Fan favorites
      color: text-primary
      styles:
        self:
          textAlign: center
      type: Badge
    elementId: new-arrivals
    variant: three-col-grid
    colors: bg-neutral-fg-dark
    styles:
      self:
        padding:
          - pb-16
          - pt-16
          - pl-16
          - pr-16
        justifyContent: center
      subtitle:
        textAlign: center
  - type: GenericSection
    title:
      text: Bundle & Save
      color: text-dark
      type: TitleBlock
    subtitle: Mix and match your favorites with curated hijab sets.
    text: >
      Build your weekly rotation with sets of 3 or 5. Save up to 20% and enjoy
      complimentary gift packaging for every bundle.
    actions:
      - label: Shop bundles
        altText: Shop bundles
        url: /#bundles
        showIcon: false
        icon: arrowRight
        iconPosition: right
        style: primary
        elementId: ''
        type: Button
    media:
      url: /images/abstract-background.svg
      altText: Gift packaging illustration
      elementId: ''
      type: ImageBlock
    elementId: bundles
    colors: bg-light-fg-dark
    styles:
      self:
        alignItems: center
        flexDirection: row-reverse
        padding:
          - pt-16
          - pl-16
          - pb-16
          - pr-16
  - type: FeaturedPeopleSection
    title:
      text: Loved by Customers
      color: text-dark
      styles:
        self:
          textAlign: center
      type: TitleBlock
    subtitle: Thousands of hijabis trust our quality and service.
    people:
      - name: Amina K.
        role: Lahore
        bio: "The chiffon quality is unmatched and drapes so beautifully. Fast delivery too!"
        image:
          url: /images/avatar4.svg
          altText: Amina K.
          type: ImageBlock
        colors: bg-light-fg-dark
        styles:
          self:
            padding:
              - pt-6
              - pb-6
              - pl-6
              - pr-6
            textAlign: left
            borderColor: border-neutral
            borderStyle: solid
            borderWidth: 1
            borderRadius: medium
            justifyContent: center
        type: Person
      - name: Sana R.
        role: Karachi
        bio: "Love the jersey essentials—no pins, no slipping, just comfort all day."
        image:
          url: /images/avatar5.svg
          altText: Sana R.
          type: ImageBlock
        colors: bg-light-fg-dark
        styles:
          self:
            padding:
              - pt-6
              - pb-6
              - pl-6
              - pr-6
            textAlign: left
            borderColor: border-neutral
            borderStyle: solid
            borderWidth: 1
            borderRadius: medium
            justifyContent: center
        type: Person
      - name: Hira M.
        role: Islamabad
        bio: "Beautiful packaging and the colors are exactly like the photos. Highly recommend."
        image:
          url: /images/avatar6.svg
          altText: Hira M.
          type: ImageBlock
        colors: bg-light-fg-dark
        styles:
          self:
            padding:
              - pt-6
              - pb-6
              - pl-6
              - pr-6
            textAlign: left
            borderColor: border-neutral
            borderStyle: solid
            borderWidth: 1
            borderRadius: medium
            justifyContent: center
        type: Person
    badge:
      label: 4.9/5 customer rating
      color: text-primary
      styles:
        self:
          textAlign: center
      type: Badge
    elementId: reviews
    variant: three-col-grid
    colors: bg-neutral-fg-dark
    styles:
      self:
        padding:
          - pb-16
          - pt-16
          - pl-16
          - pr-16
        justifyContent: center
      subtitle:
        textAlign: center
  - type: GenericSection
    title:
      text: Join the THCo. community
      color: text-dark
      type: TitleBlock
    subtitle: Get new arrivals, styling tips, and exclusive drops in your inbox.
    text: >
      Subscribe for early access to sales, restock alerts, and modest fashion inspiration.
    actions:
      - label: Subscribe
        altText: Subscribe to newsletter
        url: /#
        showIcon: false
        icon: arrowRight
        iconPosition: right
        style: primary
        elementId: ''
        type: Button
    elementId: newsletter
    colors: bg-light-fg-dark
    styles:
      self:
        alignItems: center
        flexDirection: col
        padding:
          - pt-16
          - pl-16
          - pb-16
          - pr-16
---
