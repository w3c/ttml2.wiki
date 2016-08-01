In this page I'll attempt to walk through some key questions about TTML time and how the answers are defined in TTML2 and SMIL 3 to attempt to create some logical flow that can be reviewed/critiqued/fixed etc. as needed. I may not be right first time!

### TTML constraints on SMIL

TTML syntactically constrains the permitted options to generate a semantic subset of SMIL, which in that sense make it simpler to understand some concepts:
* TTML does not permit repeating elements except on `animation`s and `set`s - `repeatDur` and `repeatCount` are not permitted on the content elements defined in [`timeContainer`](https://w3c.github.io/ttml2/spec/ttml2.html#timing-attribute-timeContainer).
* TTML does not permit `min` and `max` to be specified.

## How does SMIL talk about document begin and end times and "root temporal extent" etc?

SMIL defines:

* [document begin](https://www.w3.org/TR/2008/REC-SMIL3-20081201/smil-timing.html#q154): 
 - The start of the interval in which the document is presented is referred to as the document begin.

* [document end](https://www.w3.org/TR/2008/REC-SMIL3-20081201/smil-timing.html#q155)
 - The end of the interval in which the document is presented is referred to as the document end.

* [document duration](https://www.w3.org/TR/2008/REC-SMIL3-20081201/smil-timing.html#q156)
 - The difference between the end and the begin is referred to as the document duration.

These concepts have no clear equivalent in TTML - one view is that this is what [Root Temporal Extent](https://w3c.github.io/ttml2/spec/ttml2.html#terms-root-temporal-extent) encapsulates; another is that Root Temporal Extent defines the coordinate space for time expressions, i.e. the zero time coordinate relative to which all times are defined. [This part](https://www.w3.org/TR/2008/REC-SMIL3-20081201/smil-timing.html#Timing-EvaluationOfBeginEndTimeLists) of SMIL uses the expression "parent simple duration" which may be coincident with this coordinate space, i.e. the beginning of the parent simple duration is equal to time zero on the TTML timeline. (**Note** this may be a bit different for clock times vs media times - to be checked)

## Which elements have timing?

Any element that is in the set of [`timeContainer`s](https://w3c.github.io/ttml2/spec/ttml2.html#timing-attribute-timeContainer) (region, body, div, p, span and br) can have any of the `begin`, `end` and `dur` timing attributes.

Those are the timed elements. 

## When we have a continuous time coordinate system (`ttp:markerMode="continuous"`)

SMIL3 has this to say, informatively: [evaluation of begin and end time lists](https://www.w3.org/TR/2008/REC-SMIL3-20081201/smil-timing.html#Timing-EvaluationOfBeginEndTimeLists). TTML _should_ simplify this given that some options like multiple begin or end times, and repeating elements are not possible. 

There is a semantic distinction between time expressions that are offset times and those that are wallclock times, which in TTML is dependent on the `ttp:timeBase`. In `"media"` time base, all times are offset times relative to 0, so the beginning of the presentation is by default at media time 0. All time expressions do resolve to a value that is a positive real number of seconds. However the _interpretation_ of a time expression in a SMIL context may be as an offset time or a wallclock time. In `"clock"` time base, the outermost _specified_ times are wallclock times. If ancestors without a specified time exist, they by default begin at '0' which is by definition earlier than or equal to any wallclock time, so this presents no conflict.

### How is the begin time of a timed element calculated?

In TTML terms:

The time of an element is relative to its parent timeContainer, if one exists. There are two kinds of timeContainer, a _par_ and a _seq_.

Children of a [`par`](https://www.w3.org/TR/2008/REC-SMIL3-20081201/smil-timing.html#Timing-ParSyntax):
* begin by default at '0'
* and all times are relative to (i.e. added to) the begin of the parent element. 
* Multiple children of a `par` can be active simultaneously; 
* each child's begin time is relative to the parent's `begin`.

Children of a [`seq`](https://www.w3.org/TR/2008/REC-SMIL3-20081201/smil-timing.html#Timing-SeqSyntax):
* begin by default at the end of the previous element. 
* Any `begin` attribute acts as an offset relative to the calculated end of the previous element.
* The first child of a `seq` uses the parent element's begin as the "syncbase", i.e. its begin time is relative to its parent.
* Only one child of a `seq` is permitted to be active at any time.
* Children of `seq` elements must have a non-negative offset time expression for the begin, and cannot be event based markers.

The default begin for the _document_ is not explicitly stated in TTML. However only two possibilities exist, and they both effectively resolve to the same thing:

1. `ttp:timeBase="clock"` (regardless of `ttp:clockMode`).
    The outermost _specified_ times are wallclock times. If ancestors without a specified time exist, they by default begin at '0' which is by definition earlier than or equal to any wallclock time.

2. `ttp:timeBase="media|smpte"` (noting that we are assuming here that `ttp:markerMode="continuous"`).
    The outermost specified times are relative to the media time; Media that has no smpte time indicators begins at time 0;
    media with smpte time indicators is implicitly positioned on the smpte timeline (i.e. there's a coordinate space that both the media and the TTML both relate to). So a TTML `body` element that begins at "10:00:00:00" begins 10 hours in; the related media may also begin 10 hours in: in that case they are synchronised. Likewise in media time, there may be other related media that are playing on the same implied media timeline; this in turn may be provided by some wrapper format such as ISOBMFF. It is important that any such wrapper defines whether it is creating an implied timeContainer with an offset time on the media timeline or whether the implied parent is simply the single media timeline. If the former, TTML document instance times should be relative to the wrapper 'sample' (in ISOBMFF terminology); if the latter, they should be relative to the media timeline, sometimes known as the 'track'.

Note that the resolution of a TTML document into ISDs places `region` above `body` in the hierarchy, so the outermost element on which it is possible to place a `begin` attribute is `region`: it is possible for multiple regions to define content that is displayed simultaneously. Therefore implicitly the unstated parent time container must have something like `par` timeContainer semantics.

Time containers that only contain other time containers may begin before any content begins. For example:

```xml
<div begin="100s" ...>
   <p begin="3s" ...>Some content</p>
   <p begin="10s" ...>Some other content</p>
</div>
```

In this fragment, the div begins at 100s (relative to its parent's begin time) but no content is displayed until 3s after that when "Some content" is displayed.

To answer the question about how this example is resolved:

```xml
<body dur="6s">
<div end="10s">
...
</div>
</body>
```

In this case the `body` begins at the default begin, 0, and lasts 6s. The `div` also begins at the default begin, 0, and has a _simple duration_ of 10s but an _active duration_ (italicised SMIL terms) of 6s because it is cut off by the `body`'s `dur` attribute. There is nothing in TTML or SMIL that suggests that the begin of the `div` is somehow set back 10s relative to the end of the `body`; undefined begin times are resolved as their default value.

Note that in this specific example there's no difference in behaviour between `par` and `seq` because we can only see one child element of the `body`.

### How is the end time of an element calculated?



## How do event based timings work when `ttp:markerMode="discontinuous"`?

