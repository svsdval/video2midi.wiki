Let the documentation BEGIN ;D

***

## Sparks experiential functionality
The sparks experiential functionality used to determine the end of notes on some videos where notes follow each other:
Sparks functionality disabled:
![sparks_off](https://github.com/svsdval/video2midi/blob/master/docs/manual/use_sparks_off.gif?raw=true "use_sparks_off.gif")
Result in midi:
![sparks_off_result](https://github.com/svsdval/video2midi/blob/master/docs/manual/use_sparks_off_result.png?raw=true "use_sparks_off_result.png")

Sparks functionality enabled:
![sparks_on](https://github.com/svsdval/video2midi/blob/master/docs/manual/use_sparks_on.gif?raw=true "use_sparks_on.gif")
Result in midi:
![sparks_on_result](https://github.com/svsdval/video2midi/blob/master/docs/manual/use_sparks_on_result.png?raw=true "use_sparks_on_result.png")

***
## Snap to grid functionality
First to good result need to set a start frame [S] key, to calculate  notes time origin, then turn on "Snap to grid". Default notes snap to grid 1/32. Example below:
![snap to grid](https://github.com/svsdval/video2midi/blob/master/docs/manual/use_snap_to_grid.gif?raw=true "use_snap_to_grid.gif")
result:
![snap_to_grid_on1.png](https://github.com/svsdval/video2midi/blob/master/docs/manual/snap_to_grid_on1.png?raw=true "snap_to_grid_on1.png")


***
## Alternate colors functionality
Alternate colors functionality used for determinate notes from real video with piano keyboard, where all keys initialized with own colors and when difference between two colors ( initialized and current  ) greather, than the specified value, then keys considered as pressed.

[Watch a video with example](https://www.youtube.com/watch?v=CF7k9A8Ql7E)


***
## Rollcheck functionality:
Used for reading Synthesia notes roll to reduce false triggering of black keys. See example here: /midis/rollcheck_example_output/


reconstruction from: https://www.youtube.com/watch?v=DGjKDQc8LMM
![use_rollcheck](https://github.com/svsdval/video2midi/blob/master/docs/manual/use_rollcheck.gif?raw=true "use_rollcheck.gif")

[Watch a video with example](https://www.youtube.com/watch?v=5M-Q62Rhk54)
