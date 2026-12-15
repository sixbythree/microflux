# microFlux: sensor notes, 29–30 April 2025

Typed from Samuel's handwritten Connected Devices notebook, pages 17 and 18 ([page 17](Connected%20Devices%20-%20page%2017.svg), [page 18](Connected%20Devices%20-%20page%2018.svg)). Spelling fixed; wording kept. These pages explain how the VL53L5CX sees, and fill in details the [write-up](writeup.md) leaves out.

## 29 April 2025: reading the 8×8 grid

So I finally got the VL53L5CX to work and it's interesting. For the distance sensing, it produces an 8×8 array, and SparkFun does something interesting in the code:

It does a for loop over y, from 0 to width, and nests a for loop over x, from width to 0, and prints the distance record like `d[x + y]`.

The datasheet shows that the grid displays like:

```
56 57 58 59 60 61 62 63
48 49 50 51 52 53 54 55
40 41 42 43 44 45 46 47
32 33 34 35 36 37 38 39
24 25 26 27 28 29 30 31
16 17 18 19 20 21 22 23
 8  9 10 11 12 13 14 15
 0  1  2  3  4  5  6  7
```

But interestingly enough, if you do `d[0]` it will return 63. So:

```
d[0] = 63
d[1] = 62
d[2] = 61
  ⋮
d[7] = 56
d[8] = 55
```

So `d[x + y]` maps the data to be read row by row, snaking back and forth across the grid (drawn as a line through each row in the notebook).

So the sensor is essentially seeing like us when facing objects.

(The final sketch says the same thing in a comment: "The ST library returns the data transposed from zone mapping shown in datasheet. Pretty-print data with increasing y, decreasing x to reflect reality.")

## 30 April 2025: memory, the banner, and sticky readings

So I was running my sensor and I initialized a variable to store the sensor range data to later print it:

```cpp
String itpflux_Sensor_Reading = "";
```

And then I would update it by adding the data to the string:

```cpp
itpflux_Sensor_Reading += String(measurementData.distance_mm[x + y]);
itpflux_Sensor_Reading += "\t";
```

So this was inside of a for loop so that I could get the 8×8 array. But after like 8 seconds of running, the data the Arduino stopped. And I was confused as to why, but I later understood that it was because the memory was out of storage. So in order to keep that line of code in, I would need to reset it after every print.

---

**Success!**

So here is another update. I placed the sensor by the front door and part of the sensor grid view was blocked by the banner. However, it was only the last three columns of the grid.

```
#  #  #  #  #  ×  ×  ×
#  #  #  #  #  ×  ×  ×
#  #  #  #  #  ×  ×  ×
#  #  #  #  #  ×  ×  ×
#  #  #  #  #  ×  ×  ×
#  #  #  #  #  ×  ×  ×
#  #  #  #  #  ×  ×  ×
#  #  #  #  #  ×  ×  ×
```

And I was also encountering some strange issues. The sensor was producing sticky values. Meaning that if somebody passed by, the values wouldn't refresh back to zero after the person was gone:

3:45 pm

```
#  #  #  #  #  ×  ×  ×
#  #  #  #  #  ×  ×  ×
#  #  #  #  #  ×  ×  ×
#  #  #  #  #  ×  ×  ×
#  #  #  #  #  ×  ×  ×
#  #  #  #  #  ×  ×  ×
#  #  #  #  #  ×  ×  ×
#  #  #  #  #  ×  ×  ×
```

3:46 pm

```
5  5  #  #  #  ×  ×  ×
#  5  #  #  #  ×  ×  ×
#  #  5  #  #  ×  ×  ×
#  5  #  #  #  ×  ×  ×
#  #  5  #  5  ×  ×  ×
#  #  5  #  5  ×  ×  ×
#  #  #  5  #  ×  ×  ×
#  #  #  #  #  ×  ×  ×
```

3:47 pm

```
5  5  #  #  #  ×  ×  ×
#  5  #  #  #  ×  ×  ×
#  #  5  #  #  ×  ×  ×
#  5  #  #  #  ×  ×  ×
#  #  5  #  5  ×  ×  ×
#  #  5  #  5  ×  ×  ×
#  #  #  5  #  ×  ×  ×
#  #  #  #  #  ×  ×  ×
```

So after the person passed by, i.e. at 3:46 pm, the values wouldn't reset back to "#" after they were gone. It stayed at 5.

This was an issue because if somebody left and walked back in at the same distance, the sensor would show no change and, evidently, the count wouldn't change.

So I looked up SparkFun's GitHub and their source code, and was able to identify the different keywords that control the sensing and ranging of the sensor, with the help of chat:

**`nb_target_detected`**

- This is through `measurementData.nb_target_detected[index]`
- This is the number of targets detected in the zone
  - 0
  - 1
  - 2+

**`target_status`**

- This is through `measurementData.target_status[index]`
- This is the quality or validity of the detection in that zone
  - 0 → best
  - 1–4 → valid but lower confidence (weak reflection or near max range)
  - 5+ → invalid (no update, out of range, noise, etc.)
  - 255 → completely invalid or never updated

In addition, chat suggested a few other updates that would aid in the sensor's precision:

- `.setIntegrationTime(100)` — longer integration = better range (max 1000)
- `.setSharpenerPercent(10)` — lower = smoother data, better for dark/distant targets

## Notes on the transcription

- The handwritten notes say the values "would refresh back to zero" and "would reset back to '#'", but the next line says "It stayed at 5", so both are typed as "wouldn't".
- In the final sketch ([microflux.ino](../firmware/microflux/microflux.ino)), a zone counts as empty if it has no target, a `target_status` over 5, or a distance under 400 mm.
