All rights and credits reserved to xvotex

https://sp-mod.com/user/92651/xvotex

The mod allows changing the maximum stack size for items. And a little more…

Now allows modifying the following item parameters:

Maximum stack size
Maximum resource value
Height and width
Weight
Price
Stack size and resource values are supported for barter items, medical items, special items, repair kits, food and drinks. All other parameters should work for all items without any problems.

Sorting items with resources into stacks may not work correctly due to conflicts with other mods. I can’t track down issues across all mods, so I’ve removed them from the default config. Add them manually and test yourself.

Config can be edited at:

https://127.0.0.1:6969/bis
Parent IDs can be used to assign properties to item groups. Properties are applied only to direct children. Item IDs take priority over parent IDs.

Some parents' IDs:
57864a66245977548f04a81f - Electronics
6759673c76e93d8eb20b2080 - Flyers
57864e4c24597754843f8723 - Flammable materials
590c745b86f7743cc433c5f2 - Others
57864ee62459775490116fc1 - Batteries
57864ada245977548638de91 - Building materials
57864a3d24597754843f8721 - Jewelry
57864c8c245977548867e7f1 - Medical supplies
5448e8d04bdc2ddf718b4569 - Food
5448e8d64bdc2dce718b4568 - Drinks
567849dd4bdc2d150f8b456e - Maps
5448f3a64bdc2d60728b456a - Injectors
5448f3ac4bdc2dce718b4569 - Injury treatment
5448f3a14bdc2d27728b4569 - Drugs
5448f39d4bdc2d0a728b4568 - Medkits
543be5dd4bdc2deb348b4569 - Money
5448ecbe4bdc2d60728b4568 - Info items
5447e0e74bdc2d3c308b4567 - Special items
66abb0743f4d8b145b1612c1 - Multitools
616eb7aea207f41933308f46 - Repair kits
57864bb7245977548b3b66c2 - Tools

Other can be found on any wiki.
Most of them won't work correctly with stack size and max resource.
Price changes require a server restart. Config reload doesn’t work. Height and width changes require clearing cache. Press the “Clean Temp Files” in SPT Launcher. For all other parameters, only a client restart is required.
