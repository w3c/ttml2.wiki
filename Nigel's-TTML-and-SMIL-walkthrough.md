In this page I'll attempt to walk through some key questions about TTML time and how the answers are defined in TTML2 and SMIL 3 to attempt to create some logical flow that can be reviewed/critiqued/fixed etc. as needed. I may not be right first time! In fact, since I'm attempting to make it as simple as I can, I'm almost certain to be wrong...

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

[**GA**] This isn't quite correct. Any element that allows @begin "has timing". In particular, an element is not required to be a time container to "have timing". For example, in TTML1, the ``set`` element has timing, but is not a time container. In a wider sense, every element, even those that do not allow @begin, has timing to the extent that timing is defined by context.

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

In this case the `body` begins at the default begin, 0, and lasts 6s. The `div` also begins at the default begin, 0, and has a _simple duration_ of 10s but an _active duration_ (italicised SMIL terms) of 6s because it is cut off by the `body`'s `dur` attribute. There is nothing in TTML or SMIL that suggests that the begin of the `div` is somehow set back 10s relative to the end of the `body`; undefined begin times are resolved as their default value. Explicit negative begin times are syntactically prohibited in TTML.

Note that in this specific example there's no difference in behaviour between `par` and `seq` because we can only see one child element of the `body`.

### How is the end time of an element calculated?

These things affect the end time of an element:
* whether the parent element is a `par` or a `seq` time container
* the begin of the parent element
* the resolved begin time
* the end time (may be implicit or explicit)
* the end time of the parent (may be implicit or explicit)
* the duration of the element (may be implicit or explicit)
* the dur of the parent (may be implicit or explicit)

The implicit duration of a `par` with `endsync="last"` (which TTML specifies) ends at the last active end of the child elements.

`seq` containers may define an end with reference to an event marker or be indefinite (achieved in TTML by not specifying an `end` attribute). The implicit duration of a seq ends with the active end of the last child of the seq.
If any child of a seq has an indefinite active duration, the implicit duration of the seq is also indefinite.

This means that in TTML both permitted kinds of time container have the same end calculation semantics, helpfully, with the subtle exception that explicit end times of children of `seq` containers are relative to the end of the previous sibling (or the begin of the parent for the first one), whereas explicit end times of children of `par` containers are relative to the begin of the parent.

The `dur` attribute specifies the _simple_ duration; the `end` attribute controls the _active_ duration. In practice in TTML this means that whichever combination of 'begin+dur' and 'end' is earlier defines the end time. However a simple duration of a parent will constrain the active duration of its children, so for example:

```xml
<body dur=10s>
   <div end=15s>
...
```

results in the active duration of the div being cut off at 10s by the simple duration of the body.

An absent `dur` attribute implies 'indefinite', so the simple duration is unconstrained. Similarly an absent `end` attribute implies no end to the active duration. It is therefore possible to create an element that is displayed 'forever'.

In TTML neither lists of times nor negative offsets nor complex event markers are permitted values for `end` attributes.

Given a resolved begin time for an element and a parent end that is 'undefined':
* if the `dur` is specified but the `end` is not, the end is `resolved begin + dur`, regardless of any of the child elements.
* if the `end` is specified but the `dur` is not, the end is `end` relative to the same syncbase as the begin (see above), regardless of any of the child elements.
* if the `end` and the `dur` are specified the end is the earlier of `resolved begin + dur` and `end` relative to the same syncbase as the begin, regardless of the child elements.
* if neither the `end` nor the `dur` are specified then the end is 'whenever all the children have ended'.

If the parent end is defined and is earlier than the end time resolved as above, then the resolved end is the parent end.
If the parent end is defined and is later than or equal to the end time resolved as above, then the resolved end is as above.

Examples:

```xml
<div begin="100s" end="120s">
   <p begin="10s" end="15s">Some content</p>
</div>
...
```

Here, the p begins at 110s and ends at 115s. The div begins at 100s and ends at 120s.

```xml
<div begin="100s" end="120s">
   <p begin="10s" end="25s">Some content</p>
</div>
...
```

Here, the p begins at 110s and would end at 125s but is cut off by the div, so ends at 120s. The div begins at 100s and ends at 120s.

```xml
<div begin="100s">
   <p begin="10s" end="15s">Some content</p>
</div>
...
```

Here, the `p` begins at 110s and ends at 115s. The `div` begins at 100s and has an indefinite end - its active duration ends at 115s, which is when its children have all ended.

```xml
<div begin="100s" end="120s" dur="30s">
   <p begin="10s" end="25s">Some content</p>
</div>
...
```

Here, the `p` begins at 110s and would end at 125s but is cut off by the parent `div`'s active duration at 120s. The `div` begins at 100s and ends at 120s. The `div`'s simple duration of 30s is overridden by the earlier end implied by its `end` attribute.

## How do event based timings work when `ttp:markerMode="discontinuous"`?

