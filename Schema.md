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
    samples: {
        type: [SampleSchema],
        required: true,
        default: [null, null, null, null, null, null, null, null]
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
    },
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
    bpm: {
        type: Number,
        required: true,
        default: 120
    },
    masterVolume: {
        type: Number,
        required: true,
        default: 11
    },
}
```