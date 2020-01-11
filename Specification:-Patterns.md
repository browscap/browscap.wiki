# Introduction

Patterns in browscap are used to identify specific user agents for a specific browser and if possible additional classes such as the version, device and operating system.

User agents for the same browser, operating system and device often have parts that vary so it's not practical to match against static strings. For example, the browser might fill a portion of the user agent with a list of plugins installed.

This page describes the basic syntax and rules for patterns.

# Specification Status

Version: Pre Version Draft

Versioning not determined.

This specification has not been fully verified against current implementations.

# Syntax and Semantics

Patterns use a subset of the [glob](https://en.wikipedia.org/wiki/Glob_\(programming\)) pattern syntax which provides only the special operators `?` and `*`.

Other characters will be matched as case sensitive. By convention however, patterns should preserve the case seen in the original user agents.

To avoid noise some additional, currently soft, restrictions are imposes on patterns by convention. These are:

* `*` should never be repeated, for example, `a**b` should be `a*b`.
* A sequence of one or more of `?` can either be proceeded by or followed by `*` but not both.

A pattern should consist of at least one character and presently may only use displayable ASCII characters. In future patterns may permit UTF-8 characters. 

There is currently no specified limit on the length of a pattern but as a rule of thumb patterns over 512 characters are very likely to be ill construed. Most patterns should be under 256 characters.

There is currently no escape syntax, backslash will be matched exactly so the characters `?` and `*` cannot be matched directly. For troublesome characters, by convention `?` is used by default to represent them, as the surrounding strings are usually sufficient to identify the user agent.

Certain characters are presently not supported if they are not compatible with [INI](https://en.wikipedia.org/wiki/INI_file) headers, for example, `[` and `]`.

The length of a pattern for lookup is determined by the length of the pattern with all wildcards (`*`) removed.

# Reasoning

The current pattern syntax is extremely simple. While this makes certain capabilities difficult such as dynamic version determination, it also makes optimisation for a large set of data easier.

Should the specification change to add more capabilities then considerations should be made as to how this might impact current optimisations. Consideration of a two layer approach is recommended.

# Sample Conversions

## Normalise Case

Patterns may optionally be converted to upper case or lower case with the same applied to the user agent for comparison.

By convention, lower case should be used as most characters in patterns are already lower case.

## Sanitization

To detect and replace anomalous sequences the following may be used:

* `s/\*+/*/g`
* `s/\*(\?+)\*/*\1/g`

This is optional as patterns should not normally contain such sequences.

## To Regex

Most implementations convert globs to regex.

1. Escape any special regex characters for the implementation except `*` and `?`.
2. Replace `?` with the equivalent for the regex implementation such as `.`.
3. Replace `*` with the equivalent for the regex implementation such as `.*`.
4. Surround the pattern with start and stop anchors such as `^` and `$`.

In some cases it may not be possible to exclude `*` and `?` from escaping meaning that their escaped versions may need to be replaced instead, for example, `str_replace(preg_quote('*'), '.*', $pattern)`.

Conversion to regex is not a strict requirement but by convention is the default approach.

Performance with regex may vary especially between different implementations. It's a common assumption that regex will compile the pattern to something very optimal and the same as glob which is theoretically possible but in practice this is not so. Regex implementations should be used as a default for reference implementations but performance should be determined by benchmarks that consider both compile and match time for patterns.

The difference between regex implementations can be extreme. For example, in PHP testing `0000000000000000000000000000000000001` against `/^(0+)+$/` is fast but run the same in the console of chrome and after several minutes you'll need to kill the process.

To give an example of this, indexOf by one test is 50 times faster than a regex (precompiled/instantiated so only spending measured time on matching) that does the equivalent. If in doubt do the science, implement it, run it, time it.