[한국어](README.md) · **English**

# PhotoNav (Redesign planned) · Turn a favorite photo into a framing guide

![Two-person outline from the Daegu Modern History Museum reference and a comparison shot](docs/showcase/museum-en.png)

**“Can you take one like this?” For anyone who freezes when a friend hands them a phone.**

Even with a reference photo, it can be hard to tell how far to step back or how much background to include. PhotoNav turns the people in that photo into outlines over the camera view. Line up your friend’s face and feet, take the shot, then compare it with the original before trying again.

*The two-person outline and 77.9% similarity score come from one pair of AI-generated examples. The redesign will first be tested on full-body portraits of one person.*

[Interactive demo](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/prototype/) · [Product brief](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/) · [Redesign proposal (Korean)](docs/renewal.md)

### Current prototype

![Map, reference shot and two-person outline](docs/showcase/flow-en.png)

*The current demo uses preset photos and a simulated camera.*

## Recreate a two-person shot

1. Select the Daegu outdoor concert hall on the map and open **프레임 고르기**.
2. Choose **무대 배경 투샷**. Other frames include a selfie, a full-length shot and a sunset silhouette.
3. Match the roof to the upper contour and place the faces inside the two circles. The overlay slider changes guide visibility.

## Design decisions

[Tags and example frames](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/commit/7e0c745) let visitors choose by composition. The [revised brief](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/commit/8194032) leads with the core scenario and [opens the prototype directly](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/commit/aa18372).

## What remains to test

The [product brief](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/) covers map integration, the API and database design. The demo shows screen transitions. A field study would need to measure how often visitors reach the intended position and how long it takes them.
