# Rogue V5 on Pyxel: A Playable Critical Edition of Rogue V5

## Abstract

Rogue (1980) is a foundational work in computer RPG history, integrating procedural generation, permanent death, tile-based dungeon exploration, and inference around unidentified items. Its influence extends beyond direct roguelikes such as NetHack, Angband, ADOM, Dungeon Crawl Stone Soup, Brogue, and the Mystery Dungeon series, reaching the design vocabulary of modern games across genres.

Rogue V5 on Pyxel uses the Rogue 5.4.4 C source as a verifiable base text and reimplements its game mechanics in Python and Pyxel. The goal is not merely to make a classic game run in a modern environment, but to preserve the decisions that matter to play: clearing this Pyxel version should mean, in a meaningful gameplay sense, clearing Rogue V5. Here, Rogue V5 does not mean every experience that has circulated under the name Rogue. It means the design decisions and play structure of the V5 line.

The project also distinguishes between historical preservation and playable presentation. Strict 5.4.4 preserves the historical behavior; Normal presents a Rogue V5 lineage interpretation suitable as the standard play experience; Easy provides an entry path; Classic remains closer to the 5.4.4 identification burden.

Pyxel supports this work through Python readability, affinity with tile-based ASCII presentation, portability across desktop and web environments, and lightweight distribution. The resulting code, tests, and design documents are intended as resources for both human developers and coding agents.

## 1. Introduction

This essay presents Rogue V5 on Pyxel as a playable critical edition. A critical edition, in this sense, is not only an act of storage. It is an act of preparing a historical object so that contemporary readers, players, and developers can reach it again. In the case of Rogue V5, the object is not a fixed text on a page. It is runtime behavior: randomness, input, sight lines, combat, hunger, unidentified items, irreversible death, and the decisions that emerge from their interaction.

Rogue appeared around 1980 as an early computer RPG built around ASCII display, randomly generated dungeon levels, turn-based play, and grid movement. RogueBasin describes Rogue as the game that established the genre and inspired later roguelikes ([RogueBasin: Rogue](https://www.roguebasin.com/index.php/Rogue)). The Roguelike Gallery also treats Rogue as a family of historical playable versions, presenting Rogue V3, Rogue V4, and Rogue V5 as separate exhibits ([Roguelike Gallery](https://rlgallery.org/)). These sources are important because they show that Rogue is not only a remembered influence, but also a versioned software artifact.

The claim of this project is not that Rogue 5.4.4 is the only legitimate meaning of "Rogue V5." At the same time, "Rogue" as a whole is too broad: it would collapse V3, V5, commercial ports, clones, and Japanese reception into one achievement. This project therefore uses the Rogue 5.4.4 C source as a verifiable base text while setting the unit of achievement at Rogue V5. The claim that clearing the Pyxel version counts as clearing Rogue V5 concerns the decisions made around exploration, combat, identification, hunger, death, and return, not only visual resemblance.

## 2. Rogue and Its Sphere of Influence

The design core of Rogue cannot be reduced to a single feature. Random generation alone is not Rogue. Permanent death alone is not Rogue. ASCII display alone is not Rogue. Rogue's force comes from the compression of unknown terrain, limited resources, unidentified objects, monster contact, hunger, dungeon depth, and the return objective into small turn-by-turn decisions. RogueBasin describes Rogue as using randomly generated levels, text-mode display, and single-keystroke actions, and as defining the roguelike genre through those conventions ([RogueBasin: Rogue](https://www.roguebasin.com/index.php/Rogue)).

For that reason, Rogue's influence is not limited to games that visually resemble it. Hack, NetHack, Moria, Angband, ADOM, Dungeon Crawl Stone Soup, and Brogue belong to a direct roguelike context. In Japan, Rogue-like structures also traveled through the reception of Rogue Clone II and through the Mystery Dungeon lineage, where exploration, identification, death, and repeated attempts were translated into another design and player culture. These are not all the same lineage, but they are evidence that Rogue's design vocabulary moved across technical and cultural environments.

In contemporary usage, "roguelike" and "roguelite" often refer to a more abstract set of traits: procedural generation, restart after death, run-based variation, and build discovery. The Berlin Interpretation, created at the International Roguelike Development Conference 2008, lists high-value factors such as random environment generation, permadeath, turn-based play, grid-based play, exploration and discovery, and resource management ([Berlin Interpretation](https://www.roguebasin.com/index.php/Berlin_Interpretation)). The same page also notes that wider game culture often uses the term for combinations of procedural content and permadeath.

The Berlin Interpretation is therefore useful, but it is not a specification of Rogue's behavior. It is a framework for discussing a genre, not a preservation document for the original implementation. Rogue V5 on Pyxel does not attempt to redefine the word "roguelike." Its purpose is more concrete: to make the gameplay decisions of Rogue 5.4.4 available again as something that can be played, tested, and compared.

## 3. Diffusion of the Original Experience

"Playing Rogue" has not historically meant a single thing. RogueBasin summarizes Rogue as a Unix game that was later ported to several platforms ([RogueBasin: Rogue](https://www.roguebasin.com/index.php/Rogue)). The Roguelike Gallery presents Rogue V3, V4, and V5 as distinct playable historical exhibits ([Roguelike Gallery](https://rlgallery.org/)). In addition, `Yozvox, HistoryOfRogue.txt` summarizes IBM-PC commercial versions associated with A.I. Design and Epyx, Japanese ASCII / Epyx ports, ASCII Net availability, and the later Rogue Clone lineage. The GitHub repository [Davidslv/rogue](https://github.com/Davidslv/rogue) is available as a Rogue 5.4.4 source reference, and this project keeps a corresponding Rogue 5.4.4 C source tree under `vendor/rogue544/` as the primary local reference for game-mechanics verification.

The situation is even more layered in Japanese-language reception. [Yozvox, HistoryOfRogue.txt](http://yozvox.web.fc2.com/HistoryOfRogue.txt) is treated in this project as an important secondary source for the lineage of Rogue 5.1, Rogue 5.3, the commercial branch, Rogue Clone, Rogue Clone II, and Rogue Clone III. Because the original URL has been difficult to retrieve directly, the project preserves [provenance notes for a local copy](https://github.com/hnsol/pyxel-rogue/blob/master/docs/sources/history-of-rogue/README.md) with source path, import date, and SHA-256 hash. This preserved copy is not used as primary authority for Rogue 5.4.4 mechanics. When a claim depends on it alone, the claim should be phrased as a summary of that source rather than as an unqualified fact.

For Rogue Clone II and its Japanese descendants, Suzuki Ichiro's archive and Rogue2.Official document a Japanese Rogue Clone lineage ([Rogue_Archive.Official](https://github.com/suzukiiichiro/Rogue_Archive.Official), [Rogue2.Official](https://github.com/suzukiiichiro/Rogue2.Official)). The jRogue page also states that many recent Japanese Rogue distributions are based on Rogue Clone II, while jRogue takes the original Rogue 5.4 line as its basis; it further notes that Rogue 5.4p adds user-friendly elements such as color and a unified identify scroll ([jRogue](https://leopard-gecko.github.io/jrogue/)). These sources support a modest but important conclusion: what Japanese players have called "Rogue" has often involved ports, clones, and localized branches rather than one uniform original.

The resulting inference is that the thinning of the original experience is not merely a failure of memory. It is the product of versions, ports, clones, localizations, distribution environments, and later genre works overlapping each other. For one player, Rogue may mean Rogue 5.4.4. For another, it may mean Rogue Clone II. For another, it may mean an idea reconstructed backward from Mystery Dungeon or modern roguelites.

Making Rogue 5.4.4 explicit as the reference point therefore has two functions. First, it fixes the implementation target so that discussion of mechanics can move from impression to verification. Second, it allows Rogue Clone II, Rogue 5.4p, Japanese ports, and modern descendants to be compared as differences rather than ranked as authentic or inauthentic. This project does not deny other Rogue V5 experiences. It defines a unit of achievement that is narrower than Rogue as a whole but broader than Rogue 5.4.4 alone. If the Pyxel version uses 5.4.4 as its base text while preserving the play decisions of the V5 line, clearing it can be claimed as clearing Rogue V5.

## 4. Design Principles of This Project

TODO

## 5. Pyxel as an Implementation Platform

TODO

## 6. Difficulty Modes as Critical Apparatus

TODO

## 7. Cultural Inheritance in the Age of AI

TODO

## 8. Cultural Significance

TODO

## 9. Limitations and Future Work

TODO

## 10. Conclusion

TODO
