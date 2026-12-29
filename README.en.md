[한국어](README.md) · **English**

# PhotoNav (Redesign planned) · Finding the camera position

![PhotoNav · AI concept for finding a spot and framing a portrait](docs/showcase/photonav.png)

**The map says you have arrived at the concert hall. Where did the photographer stand?**

At the same plaza, changing the camera position changes where the roof falls in the frame. PhotoNav takes the visitor from a map pin to a reference shot, then helps line up the background and the people in it.

### Current prototype

![Map, reference shot and two-person outline](docs/showcase/flow-en.png)

*The [clickable prototype](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/prototype/) uses a simulated camera.*

## Recreate a two-person shot

1. Select the Daegu outdoor concert hall on the map and open **프레임 고르기**.
2. Choose **무대 배경 투샷**. Other frames include a selfie, a full-length shot and a sunset silhouette.
3. Match the roof to the upper contour and place the faces inside the two circles. The overlay slider changes guide visibility.

## Design decisions

[Tags and example frames](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/commit/7e0c745) let visitors choose by composition. The [revised brief](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/commit/8194032) leads with the core scenario and [opens the prototype directly](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/commit/aa18372).

## What remains to test

The [product brief](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/) covers map integration, the API and database design. The demo shows screen transitions. A field study would need to measure how often visitors reach the intended position and how long it takes them.
