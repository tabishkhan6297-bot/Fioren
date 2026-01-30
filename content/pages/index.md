---
title: Home
slug: /
sections:
  - type: GenericSection
    title:
      text: New season, new style
      color: text-dark
      type: TitleBlock
    subtitle: Kalles fashion edit
    text: >
      Discover effortless essentials, elevated basics, and statement pieces built
      for your everyday wardrobe. Shop curated collections designed to mix,
      match, and layer with ease.
    actions:
      - label: Shop Women
        altText: Shop women collection
        url: /
        showIcon: false
        icon: arrowRight
        iconPosition: right
        style: primary
        elementId: ''
        type: Button
      - label: Shop Men
        altText: Shop men collection
        url: /
        showIcon: false
        icon: arrowRight
        iconPosition: right
        style: secondary
        elementId: ''
        type: Button
    media:
      url: /images/hero.svg
      altText: Model wearing neutral outfit
      elementId: ''
      type: ImageBlock
    badge:
      label: Spring 2024
      color: text-primary
      type: Badge
    elementId: ''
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
  - subtitle: As featured in
    images:
      - url: /images/empathy-logo.svg
        altText: Empathy logo
        type: ImageBlock
      - url: /images/wellster-logo.svg
        altText: Wellster logo
        type: ImageBlock
      - url: /images/vise-logo.svg
        altText: Vise logo
        type: ImageBlock
      - url: /images/telus-logo.svg
        altText: Telus logo
        type: ImageBlock
      - url: /images/contenful-logo.svg
        altText: Contentful logo
        type: ImageBlock
    motion: move-to-left
    colors: bg-light-fg-dark
    styles:
      self:
        justifyContent: center
      subtitle:
        textAlign: center
    type: ImageGallerySection
  - type: FeaturedItemsSection
    title:
      text: Shop by category
      color: text-dark
      styles:
        self:
          textAlign: center
      type: TitleBlock
    subtitle: Curated collections inspired by the Kalles edit
    items:
      - type: FeaturedItem
        title: New Arrivals
        subtitle: 120+ styles
        text: >-
          Fresh drops in modern neutrals, relaxed tailoring, and soft knits.
        actions:
          - label: Shop now
            url: /
            showIcon: true
            icon: arrowRight
            iconPosition: right
            style: secondary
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
        image:
          type: ImageBlock
          altText: New arrivals collection
          elementId: ''
          url: /images/abstract-feature1.svg
          styles:
            self:
              borderRadius: x-large
      - title: Best Sellers
        subtitle: Customer favorites
        text: >-
          The most-loved silhouettes, elevated denim, and premium outerwear.
        image:
          url: /images/abstract-feature2.svg
          altText: Best sellers collection
          elementId: ''
          type: ImageBlock
        actions:
          - label: Shop now
            url: /
            showIcon: true
            icon: arrowRight
            iconPosition: right
            style: secondary
            type: Link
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
        type: FeaturedItem
      - title: Accessories
        subtitle: Finish the look
        text: >-
          Layered jewelry, minimal bags, and staple footwear for every outfit.
        image:
          url: /images/abstract-feature3.svg
          altText: Accessories collection
          elementId: ''
          type: ImageBlock
        actions:
          - label: Shop now
            url: /
            showIcon: true
            icon: arrowRight
            iconPosition: right
            style: secondary
            type: Link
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
        type: FeaturedItem
    actions: []
    badge:
      label: Featured
      color: text-primary
      styles:
        self:
          textAlign: center
      type: Badge
    elementId: ''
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
      text: End of season sale
      color: text-dark
      styles:
        self:
          textAlign: left
      type: TitleBlock
    subtitle: Up to 40% off essentials
    text: |-
      Clean silhouettes and premium fabrics, now with limited-time pricing.
      Upgrade your wardrobe with layering pieces made to last.
    actions:
      - label: Shop sale
        url: /
        icon: arrowRight
        iconPosition: right
        style: primary
        type: Button
      - label: View lookbook
        url: /
        showIcon: true
        icon: arrowRight
        iconPosition: right
        style: secondary
        type: Link
    media:
      url: /images/hero2.svg
      altText: Sale promotion visual
      type: ImageBlock
    badge:
      label: Limited time
      color: text-primary
      type: Badge
    colors: bg-light-fg-dark
    styles:
      self:
        alignItems: center
        flexDirection: row-reverse
  - title:
      text: Trending picks
      color: text-dark
      styles:
        self:
          textAlign: center
      type: TitleBlock
    subtitle: Style-forward pieces inspired by Kalles edits
    items:
      - title: Oversized wool coat
        tagline: Neutral outerwear
        subtitle: $129
        text: |
          Soft brushed wool with a relaxed silhouette.
        image:
          url: /images/abstract-feature1.svg
          altText: Oversized wool coat
          styles:
            self:
              borderRadius: x-large
          type: ImageBlock
        colors: bg-light-fg-dark
        styles:
          self:
            padding:
              - pt-8
              - pl-8
              - pb-8
              - pr-8
            borderRadius: x-large
            flexDirection: col
        type: FeaturedItem
      - title: Rib knit set
        tagline: Lounge edit
        subtitle: $79
        text: |
          Matching top and pants in a stretch rib knit.
        image:
          url: /images/abstract-feature2.svg
          altText: Rib knit set
          styles:
            self:
              borderRadius: x-large
          type: ImageBlock
        colors: bg-light-fg-dark
        styles:
          self:
            padding:
              - pt-8
              - pl-8
              - pb-8
              - pr-8
            borderRadius: x-large
            flexDirection: col
        type: FeaturedItem
      - title: Leather mini bag
        tagline: Accessories
        subtitle: $49
        text: |
          Structured leather bag with adjustable strap.
        image:
          url: /images/abstract-feature3.svg
          altText: Leather mini bag
          styles:
            self:
              borderRadius: x-large
          type: ImageBlock
        colors: bg-light-fg-dark
        styles:
          self:
            padding:
              - pt-8
              - pl-8
              - pb-8
              - pr-8
            borderRadius: x-large
            flexDirection: col
        type: FeaturedItem
    variant: three-col-grid
    colors: bg-neutral-fg-dark
    styles:
      self:
        padding:
          - pt-16
          - pl-8
          - pb-16
          - pr-8
        justifyContent: center
      subtitle:
        textAlign: center
    type: FeaturedItemsSection
  - title: Divider
    colors: bg-light-fg-dark
    styles:
      self:
        padding:
          - pt-7
          - pl-7
          - pb-7
          - pr-7
    type: DividerSection
  - type: CarouselSection
    title: null
    subtitle: Customers love the Kalles experience
    items:
      - title: >-
          “Everything fits perfectly. The fabric feels premium and the shipping
          was fast.”
        tagline: Verified buyer
        subtitle: 'Nia L., New York'
        text: >-
          I ordered a full capsule and every piece mixes well. The quality is
          unbeatable for the price.
        image:
          url: /images/person-placeholder-light.png
          altText: Nia L.
          styles:
            self:
              borderRadius: full
          type: ImageBlock
        actions: []
        colors: bg-neutralAlt-fg-dark
        styles:
          self:
            padding:
              - pt-9
              - pb-9
              - pl-9
              - pr-9
            textAlign: left
            borderRadius: large
            flexDirection: row
            justifyContent: center
        type: FeaturedItem
      - title: >-
          “The styling is exactly what I see on Kalles—clean, minimal, and chic.”
        tagline: Repeat customer
        subtitle: 'Jordan P., Austin'
        text: >-
          The knit set is now my everyday uniform. Love the neutral palette and
          easy layering.
        image:
          url: /images/person-placeholder-light.png
          altText: Jordan P.
          styles:
            self:
              borderRadius: full
          type: ImageBlock
        actions: []
        colors: bg-neutralAlt-fg-dark
        styles:
          self:
            padding:
              - pt-9
              - pb-9
              - pl-9
              - pr-9
            textAlign: left
            borderRadius: large
            flexDirection: row
            justifyContent: center
        type: FeaturedItem
      - title: >-
          “Beautiful packaging, fast delivery, and the coat looks incredible.”
        tagline: Verified buyer
        subtitle: 'Sasha K., Toronto'
        text: >-
          I wear the coat daily. It looks far more expensive than it is.
        image:
          url: /images/person-placeholder-light.png
          altText: Sasha K.
          styles:
            self:
              borderRadius: full
          type: ImageBlock
        actions: []
        colors: bg-neutralAlt-fg-dark
        styles:
          self:
            padding:
              - pt-9
              - pb-9
              - pl-9
              - pr-9
            textAlign: left
            borderRadius: large
            flexDirection: row
            justifyContent: center
        type: FeaturedItem
    elementId: null
    variant: next-prev-nav
    colors: bg-light-fg-dark
    styles:
      self:
        justifyContent: center
      subtitle:
        textAlign: center
  - title:
      text: Join the Kalles community
      color: text-dark
      type: TitleBlock
    subtitle: Sign up for early access and exclusive offers
    text: |-
      Be the first to shop new drops, receive personalized styling tips, and
      unlock members-only promotions.
    media:
      fields:
        - name: name
          label: Name
          hideLabel: true
          placeholder: Your name
          isRequired: true
          width: full
          type: TextFormControl
        - name: email
          label: Email
          hideLabel: true
          placeholder: Your email
          isRequired: true
          width: full
          type: EmailFormControl
      elementId: newsletter-form
      styles:
        self:
          padding:
            - pt-6
            - pb-6
            - pl-6
            - pr-6
          borderColor: border-dark
          borderStyle: solid
          borderWidth: 1
          borderRadius: large
      type: FormBlock
      submitButton:
        type: SubmitButtonFormControl
        label: Subscribe
        showIcon: false
        icon: arrowRight
        iconPosition: right
        style: primary
        elementId: null
    badge:
      label: Newsletter
      color: text-primary
      type: Badge
    colors: bg-light-fg-dark
    type: GenericSection
seo:
  metaTitle: Home - Kalles Theme Clone
  metaDescription: Fashion-forward essentials inspired by the Kalles Shopify theme.
  socialImage: /images/main-hero.jpg
  type: Seo
type: PageLayout
---
