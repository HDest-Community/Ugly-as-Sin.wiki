# Introduction

In much the same way that Ugly as Sin hooks into various Hideous Destructor systems, 3rd-party mutators can hook into Ugly as Sin, without changing any code in the base mod. In the future, Ugly as Sin may also be extended with a dedicated "modding API" and code hooks to make this process easier. This page will describe some ways this can be done, with examples.

# Mutator examples

* [**Loot Extender**](https://gist.github.com/caligari87/874bd00f6ec6fb55cd7688c0374fc806) - A mutator for the Corpse Looting module. Injects a blue potion to the `DragonGuard` class loot list.
