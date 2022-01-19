For a thorough introduction to kalman filters check out the website: https://www.kalmanfilter.net/

Kalman filters are a very common state estimation technique when all you have are noisy measurements. We can use one to perform the same basic function snapback capacitors do, but with a lot more control over how the filtering is done. My goal was to make a controller which will filter out snapback while still remaining responsive to fast inputs like dashback and pivots.

To do this I made 2 adjustments to the kalman filter: I added damping (a "force" inversely proportional to the velocity) to the state transition matrix, and I made the measurement and process variance position dependent.

The added damping is what makes the filter try to smooth out the unwanted snapback oscillations, the filter 'thinks' that the stick should move slowly. The variances tell the filter whether it should trust what it 'thinks' should happen vs what it is actually measuring.

If the measurement variance is high (eg the measurements are noisy) then the filter should trust those measurements less. Conversely, if someone is pushing the stick around very fast (high process variance) then what the filter 'thinks' is happening is likely wrong, and it should trust the measurements more. So if we have high measurement variance and low process variance, the filter will mostly ignore the measurements and the signal will be very smooth. If we have low measurement variance and high process variance, the filter will track the measurements very closely, reacting fast to any changes.

I found that a good combination of variances is to use a x^6 relationship between the stick position and the variances:

![Variance](https://www.dropbox.com/s/7hprdr3xz3non0l/Variance.png?raw=1)

This gives the desired behavior of smoothing things when the stick is centered, but reacting very fast when the stick is near the gate. It allows for for reasonable snapback performance:
![snapback](https://www.dropbox.com/s/9c2fvkmvdjq4pan/PhobGCC%20snapback%20response.png?raw=1)

And pivots:
![pivot](https://www.dropbox.com/s/b1nram2f9w66fm3/PhobGCC%20Pivot%20Response.png?raw=1)

You can see how initially the filter does not respond to the stick being moved away from the center during the initial dash (A). Once the stick gets near the gate the filter 'catches up' quickly and follows the stick very closely. When the stick starts to move across (B) the filter follows, but slows down more than the stick does near the center. This is because at this point the filter doesn't know if the stick is going to snapback or keep going. Once the stick passes through the center and reaches the gate on the other side (C) the filter once again 'catches up'. The stick is then released and the resulting snapback gets filtered out (D).