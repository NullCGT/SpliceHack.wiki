## The way things currently work:

When you gain a level you can switch to a new active role.

Some things are disabled on your old role: 
* intrinsics like cold res or speed
* role-based perks like wizards writing unknown scrolls, ability to throw Mojo

Some things are kept from your old role:
* HP and Pw
* you keep all of your skills trained thus far, but
  * weapon and spell skills can now be advanced according to the maximums of your NEW role.
  * role skills (like power attack, or dragon taming) have their skill caps unlocked permanently if you either A, started as the relevant role at the beginning of the game, or B, advanced 5 levels in that role. at least i think that's how it's supposed to work. not totally clear.

Original commit: https://github.com/NullCGT/SpliceHack/commit/88c831c

## Some ways things could work:

* might be groovy for your original, first role to have a bit more meaning. In part because your ascension dumplog will generally say you are a Valk if your first level was valk. Keeping one role perk might be nice?
  * if you want clerics to keep their buc-testing ability for instance, it would need to check `original_role` where it currently checks to see that you're currently `PM_CLERIC`.

## Questions

* does riding get treated specially? it looks like it might get treated specially.
* how do species skills interact with this system? like as a merfolk with trident skill.