[한국어](README.md) · **English**

# PhotoNav (Redesign planned) · Finding the camera position

![Two-person outline from the Daegu Modern History Museum reference and a comparison shot](docs/showcase/museum-en.png)

**Same building, different shot. Why do the two people look smaller?**

PhotoNav turns a reference pose into a transparent guide. In the comparison shot, the pair stand to the right of the outline and their feet sit above it. The photographer can use those differences to adjust distance and framing.

*The project used these AI sample images and the original transparent guide to study framing at Daegu Modern History Museum. The interactive demo below uses a separate concert hall scene.*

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
