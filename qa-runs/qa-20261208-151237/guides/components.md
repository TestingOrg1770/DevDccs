---
title: "Components"
description: "Every rich component."
---

This page exercises every rich component. Marker: quokkaflux.

## Callouts

<Info>
  Informational callout with **bold**, *italic*, `code` and a [link](https://example.com).
</Info>

<Note>
  A note for the reader.
</Note>

<Tip>
  A helpful tip.
</Tip>

<Warning>
  Something to be careful about.
</Warning>

<Danger>
  A critical warning.
</Danger>

<Check>
  Completed successfully.
</Check>

<Check>
  Also completed.
</Check>

<Warning>
  Caution alias.
</Warning>

<Callout>
  A plain callout.
</Callout>

## Cards

<CardGroup cols={2}>
  <Card title="Installation" icon="rocket" href="https://example.com/install">
    Install the thing.
  </Card>

  <Card title="Configuration" href="https://example.com/config">
    Configure the thing.
  </Card>
</CardGroup>

## Steps

<Steps>
  <Step title="Install dependencies">
    Run the installer.
  </Step>

  <Step title="Start the server">
    Start it.
  </Step>
</Steps>

## Tabs

<Tabs>
  <Tab title="npm">
    Use npm.
  </Tab>

  <Tab title="yarn">
    Use yarn.
  </Tab>
</Tabs>

## Accordions

<AccordionGroup>
  <Accordion title="What is this?">
    A QA fixture page.
  </Accordion>

  <Accordion title="Is it safe to delete?">
    Yes.
  </Accordion>
</AccordionGroup>

## Code

<CodeGroup>
```bash npm
npm install qa-fixture
```

```bash yarn
yarn add qa-fixture
```
</CodeGroup>

```javascript
const answer = 42
console.log(answer)
```

## Table

| Name | Value |
| --- | --- |
| alpha | 1 |
| beta | 2 |

## Update

<Update date="2026-12-01" version="1.0.0" tags="Feature">
  First release of the QA fixture.
</Update>
