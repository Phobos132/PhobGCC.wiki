For a thorough introduction to kalman filters check out the website: https://www.kalmanfilter.net/

Kalman filters are a very common way state estimation technique when all you have are noisy measurements. We can use one to perform the same basic function snapback capacitors do, but with a lot more control over how the filtering is done. My goal was to make a controller which will filter out snapback while still remaining responsive to fast inputs like dashback and pivots.

To do this I made 2 adjustments to the kalman filter: I added damping (a "force" inversely proportional to the velocity) to the state transition matrix, and I made the measurement and process variance position dependent. This combination allows for excellent snapback performance:
![snapback](https://www.dropbox.com/s/9c2fvkmvdjq4pan/PhobGCC%20snapback%20response.png?raw=1)

And pivots:
![pivot](https://www.dropbox.com/s/9c2fvkmvdjq4pan/PhobGCC%20snapback%20response.png?raw=1)

WIP, to be completed