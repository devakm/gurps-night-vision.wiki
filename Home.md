# Night Vision for GURPS Game Aid (GGA)

This module is a GGA implementation of the **Night Vision** advantage, based on a Warhammer mod by **TheFirst05**, with permission.

It adds a visual interpretation of the **Night Vision** talent based on GURPS rules. 

The effective dim illumination radius of all light sources is extended for a selected token with **Night Vision**. 

In GURPS, **Night Vision** does not let you see in complete darkness, it just makes light sources illuminate a larger area. 

I recommend setting the token sight range to 1 grid unit, but feel free to use whatever you prefer. GURPS is all about playing the way you like to play.

## Examples

Normal human Foundry default sight in a dark area with no special vision talent:

![NormalVision1](https://github.com/user-attachments/assets/e20117e8-e082-492d-89aa-b0e0abad6254)

Human viewing two lights in a completely dark scene when the token has Vision Range 1:

![NormalVision2](https://github.com/user-attachments/assets/cc12ece4-1b9a-4b80-b536-65d29c3f7383)

Same scene viewed by a token who has Night Vision 1 advantage:

![NightVision_L1](https://github.com/user-attachments/assets/d606ed33-aaac-40f2-bf70-9ecfda1530c3)

Same scene viewed by a token who has Night Vision 3:

![NightVision_L3](https://github.com/user-attachments/assets/6acaae8f-9bfd-49a3-bf1c-440dfa92e80c)

## Details
Night Vision for GURPS Game Aid (GGA). 

FVTT/GGA implementation of the Night Vision advantage, based on a Warhammer mod by TheFirst05, with permission.

This module partially automates the Night Vision talent in the gurps system. The effective dim illumination radius of all light sources is extended for a selected token with the Night Vision talent or trait.

Night Vision does not let you see in complete darkness, it just makes light sources illuminate a larger area. I recommend setting the token sight range to 1 grid unit, but feel free to use whatever you prefer. GURPS is all about playing the way you like to play.

The inspiration for this module is that in GURPS RAW Night Vision has no effect in areas that are completely dark, but if there is even a small amount of light then Night Vision reduces the penalties by -1 per level. 

How would this work visually in a VTT like Foundry? 

One typical solution is to just assign a vision range to the token, but even assigning a sight range based on Night Vision level felt awkward to me. It renders moot the practical difference between a 1-point advantage like Night Vision and a 25-point advantage like Dark Vision. 

I wanted to see a difference between Night Vision 3 and Night Vision 9 represented visually in-game. Increasing the radius of light sources for tokens that have Night Vision seems like the only way to approximate it.

Note that light sources like torches or candles don't illuminate much area, so in a large open area of a map with no ambient light there will still be areas with complete darkness.

Requires: [GGA 17.16+](https://github.com/crnormand/gurps/tree/main)










