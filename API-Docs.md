# Methods

### hash();
![Method](https://i.imgur.com/cwvTQCx.png)

Hash an image according to the provided algorithm

* **image**: String (path) or Buffer of a image file
* **algorithm (_optional_)**: `'dhash'` or `'phash'` | Default: `'phash'`

> returns `string`

```ts
const hash = await hikaku.hash(image, algorithm);
```

### compare();
![Method](https://i.imgur.com/cwvTQCx.png)

Compare two given images

* **imageA**: String (path) or Buffer of image file
* **imageB**: String (path) or buffer of image file
* **options**: [ComparisonOptions](https://github.com/myur4/tamayo/wiki/API-Docs#comparisonoptions)

> returns [DistanceResult](https://github.com/myur4/tamayo/wiki/API-Docs#distanceresult)
```ts
const result = await hikaku.compare(imageA, imageB, options);
```

### compareHash();
![Method](https://i.imgur.com/cwvTQCx.png)

Compare two given images

* **hashA**: String (hash)
* **hashB**: String (hash)
* **options**: [ComparisonOptions](https://github.com/myur4/tamayo/wiki/API-Docs#comparisonoptions)

> returns  [DistanceResult](https://github.com/myur4/tamayo/wiki/API-Docs#distanceresult)
```ts
const result = await hikaku.compareHash(imageA, imageB);
```

# Types

### ComparisonOptions
![Type](https://i.imgur.com/CyN9HgQ.png)

 - algorithm:  which algorithm will be used to hash and compare the images
 - humanize (_optional_): if true, the `distance` (int) will be resolved into a `string` which displays simple texts to define the semelliance level detected in the comparison using the parameters defined in this table:

| Distance | Humanized Result  |
|----------|-------------------|
| 0        | "identical"       |
| > 0 < 5  | "high similarity" |
| > 5 < 10 | "low similarity"  |
| > 10     | "different"       |

TypeScript representation:
```ts
type ComparisonOptions  = {
algorithm:  'phash' | 'dhash';
humanize?: boolean;
};
```

### DistanceResult
![Type](https://i.imgur.com/CyN9HgQ.png)

> Lower distance means higher similarity, which 0 is considered identical.

- distance: `number` or `string` 
- hashes:
   - hashA: Calculated hash from imageA
   - hashB: Calculated hash from imageB

TypeScript representation:
```ts
export type DistanceResult  = {
distance: number | string;
hashes?: { hashA: string; hashB: string };
};
```
