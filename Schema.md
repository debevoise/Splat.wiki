# Database Schema

## samples

```
{
    name: {
        type: String,
        required: true
    },
    url: {
        type: String,
        required: true
    }
}
```

## tracks

```
{
    pattern: {
        type: Array,
        required: true,
        default: [false, false, false, false, false, false, false, false]
    },
    sample: {
        type: SampleSchema,
        required: true
    },
    volume: {
        type: Number,
        required: true,
        default: 11
    },
    pitch: {
        type: Number,
        required: true,
        default: 0
    }
}
```

## sequences

```
{
    tracks: {
        type: [TrackSchema],
        required: true,
        default: [null, null, null, null, null, null, null, null]
    },
    tempo: {
        type: Number,
        required: true,
        default: 120
    },
    masterVolume: {
        type: Number,
        required: true,
        default: 11
    }
}
```

## themes
```
{
    name: {
        type: String,
        required: true
    },
    samples: {
        type: [SampleSchema],
        required: true,
        default: []
    }
}
```