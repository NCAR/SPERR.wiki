(This is a collection of style guidelines that are not very well organized yet.)

1. Use the [AAA (Almost Always Auto)](https://cginternals.github.io/guidelines/articles/almost-always-auto/) style. 
More discussion on this style can be found on this Herb Sutter's [post](https://herbsutter.com/2013/08/12/gotw-94-solution-aaa-style-almost-always-auto/).
2. When using macros (e.g. `#ifdef QZ_TERM`) for selected compilation, if there's only one section (i.e., no `#else` or `#elif`) then don't add a blank line *just* for the macros.
If there are more than one section (i.e., with `#else` or `#elif`) then use a blank line before `#ifdef` and after `#endif`.