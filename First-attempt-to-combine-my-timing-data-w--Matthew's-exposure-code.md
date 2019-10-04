So I added 
<pre>
def get_exposure(self, skycoord, base_spectrum=None,   edom = np.logspace(2,5,13) ):
    ...
</pre>
 to exposure.LiveTime, following Matthew's suggestions. See the "exposure development" notebook for a test with 5-months of Vela data.
Still to do:
* expand to more data, check performance
* verify that exposure is related to number of photons! 