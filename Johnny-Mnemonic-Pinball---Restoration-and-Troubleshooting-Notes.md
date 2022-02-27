# Upgrades
## EPROM Game Rom V1.2R
```
**Latest Version**
Version 1.2
Date: October 31, 1995
U6: Checksum: FD12 (R – Regular)
U6: Checksum: DB12 (B – Belgium/Canada)
```
**EPROM In My Machine**
- V1.1R
- 27c040-12 / EP9236481

**READ THIS**
- https://www.flippers.be/basics/101_eproms.html

What is in it?
IC 27C040-12 EPROM 4M-Bit 120ns CMOS Ultraviolet Erasable Programmable Rom / 32 pin

**Atmel AT27C040** are 70ns read time.

**ROM Downloads**
- http://www.robertwinter.com/pinball/dotcom/tech/wpcroms.html

# Mods

## Instruction Card
Printout instruction card from:
http://www.pinballcards.com/Search?submit_form=0&search=johnny+mnemonic

## ColorDMD
- https://shop.colordmd.com/colordmd-replacement-display-for-johnny-mnemonic-pinball-machine/


## Lighting
- LED Spotlights?
All UltiFlux LED's have a build in AC-DC rectifier and condensator to avoid flickering and ghosting!

# Body Restoration
## Decals

\- https://pinballdecalseu.com/shop/johnny-mnemonic-pinball-cabinet-decals-set/
\- [ebay.com link: itm](https://ebay.com/itm/303651822380?mkcid=1&mkrid=711-53200-19255-0&siteid=0&campid=5337059215&customid=&toolid=10001&mkevt=1)
\- https://www.pinball.center/en/shop/pinball-parts-by-game/johnny-mnemonic/9955/cabinet-decal-set-for-johnny-mnemonic?c=2101
\- https://classic-arcades.com/shop?keywords=johnny&olsPage=products%2Findianapolis-500-decals-next-gen FAULTY



# Game Upgrades, Repairs and Issues Encountered

## Batteries vs NVRAM
[PinSide - Installing Barakandl's NVRAM Battery Eliminator- Vid's Review](https://pinside.com/pinball/forum/topic/installing-barakandls-nvram-battery-eliminator-vids-review)
Andrew "Barakandl" here on pinside, sells RAMTRON FM1608 NVRAM chips that eliminate the need for batteries.
They cost (depending on how many you buy) $8-12 USD. This makes for a VERY affordable solution.

**Chips to Buy**

- RAMTRON FM1608 NVRAM
- Requires a 28 pin socet
- 1pc 6116 NVRAM Adapter - FM16W08 SMT to DIP24 - $15 + $2 shipping
- 16 adapter FM16W08 SMT to DIP24
- 6264 NVRAM Module
- [Aliexpress - FM1608-120-PG](https://www.aliexpress.com/item/4000626844449.html?spm=a2g0o.cart.0.0.43803c00NZzZ2O&mp=1)

![](https://i.imgur.com/x3LqF0U.png)
- Sharp
- LH5268A-10LL
- 9519 5 DC

**Buy From**

- https://nvram.weebly.com/
  - 6264 NVRAM Adapter 
- 


## Glove not Grabbing

Solenoid tests 1-7 failed

| Part Number   | Part           |                   |
| ------------- | -------------- | ----------------- |
| 5731-10356-00 | F101-F105,F116 | Fuse S-B, 3A 250V |

Purchased form [Jaycar Electronics 3AG / SBLOW 3A 32x6mm $1.45](https://www.jaycar.com.au/1-5a-3ag-slow-blow-fuse/p/SF2227)

# Links
- [Johnny Mnemonic Owner's Club](https://pinside.com/pinball/forum/topic/johnny-mnemonic-is-there-an-owners-club-yet)
- [IPDB Johnny Mnemonic](https://www.ipdb.org/machine.cgi?id=3683)

## Restoration Links
- [A&F Pinball Restorations - Johnny Mnemonic](https://www.afpinball.com/restorations/johnny-mnemonic)
- [A&F Pinball Restorations - Johnny Mnemonic #2](https://www.afpinball.com/restorations/johnny-mnemonic-2)

## Spare Parts
- https://www.ministryofpinball.com/en/catalogsearch/result/?q=johnny+mnemonic
- https://www.pinball.center/en/shop/pinball-parts-by-game/johnny-mnemonic/3386/game-rom-for-johnny-mnemonic-1.2-u6
- https://www.marcospecialties.com/control/keywordsearch?SEARCH_STRING=JOHNNY+MNEMONIC+
- https://www.pinballspareparts.com.au/

# ROM Revision History
       Version 1.2
       Date: October 31, 1995
U6:    Checksum: FD12 (R - Regular)
U6:    Checksum: DB12 (B - Belgium/Canada)

       This version works with sound revision 1.0.

Changes from revision 1.1:

        Corrected an erroneous error report on hand detected during burn-in.
    
        Increased hand popper kick strength slightly for use when
        hand is broken.
    
        Made the matrix award relative position more random.
    
        Incorporated new Tournament Mode code fixes.


       Version 1.1
       Date: October 2, 1995
U6:    Checksum: AF11 (R - Regular)
U6:    Checksum: 8D11 (B - Belgium/Canada)

       This version works with sound revision 1.0.

Changes from revision 1.0:

        The text "TO ADVANCE YAKUZA" and "POWER MASTER" now fits the
        display in all languages.
    
        Added a ball search delay at the end of Powerdown during the
        "YOU ARE THE MASTER" speech.


       Version 1.0
       Date: October 2, 1995
U6:    Checksum: C010 (R - Regular)
U6:    Checksum: 9E10 (B - Belgium/Canada)

       This is the release of software for production.
    
       This version requires sound revision 1.0:

U2:    Checksum: AF00
U3:    Checksum: BC00
U4:    Checksum: A400
U5:    Checksum: B900
U6:    Checksum: 0F00
U7:    Checksum: C100
U8:    Checksum: 0E00

Changes from revision 0.4:

        Added a cyberspace multiball lamp effect.
    
        Fixed a condition where the left diverter did not always open
        following a ball plunge into the jets.
    
        Fixed a condition where following the first Cyberspace Multiball,
        the hand popper shot call arrow would be lit for no reason.
    
        Changed the throwing spikes to carry from ball-to-ball until they
        are completed the first time.
    
        Can now cancel buy-in on the launch button.
    
        Added a game over lamp effect.
    
        Corrected a display error where at game over with multiple players,
        a portion of the final player up's score would be partially wiped
        away.
    
        Added (non Tournament) hand cabinet button cheat codes. 
    
        Changed touch tone multiball jackpot rules to be worth the effort of
        making the shots.
    
        Now the hand is moved to the back during game over to improve the
        chances of the hand being in an optimal position for shipment.
    
        If we determine the hand to be broken, and we are trying to clear
        the hand popper (except in multiball) the diverter is opened to give
        the ball additional room to exit.
    
        Fixed a condition where the game over music would terminate
        prematurely.
    
        Improved flaky ball-in-hand switch behavior.
    
        Changed hand popper behavior to switch to a soft kick after failing
        to clear, when the hand is not marked bad.


       Version 0.4
       Date: August 25, 1995
U6:    Checksum: CC04 (R - Regular)
U6:    Checksum: A204 (B - Belgium/Canada)

       This is the release of software for production of sample games.