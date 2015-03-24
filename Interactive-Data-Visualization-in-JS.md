#Visualization in JS

---

##Graphing Libraries 
---
Given the fact that d3 can be more tricky to work with, @levbrie suggested we work with nvd3

Libraries we're interested in using are

##[nvd3](http://nvd3.org/) 
- inspired by Mike Bostock's [Towards Reusable Charts](http://bost.ocks.org/mike/chart/)
- **Editable examples of nvd3 are [here](http://nvd3.org/livecode/)**
![nvd3](http://cl.ly/image/2G3u3K302O2B/Image%202015-02-23%20at%2010.19.16%20AM.png)
![editable examples](http://cl.ly/image/0o0k2F472T1L/Image%202015-02-23%20at%2010.36.28%20AM.png)

##[angular-nvd3](https://github.com/krispo/angular-nvd3)
- an AngularJS directive for NVD3 reusable charting library (based on D3)
![angular-nvd3](http://cl.ly/image/213p1X1U2z2M/Image%202015-02-23%20at%2010.27.28%20AM.png)

##[d3](http://d3js.org/)
- [Super useful example](http://briantford.com/blog/angular-d3) of D3 visualization with AngularJS to analyze commit data for a given project
![d3](http://f.cl.ly/items/333z3L0v272D0h270E3H/Image%202015-02-23%20at%2010.17.53%20AM.png)

##[Rickshaw](http://code.shutterstock.com/rickshaw/)
![Rickshaw](http://cl.ly/image/2T2V441X0k3p/Image%202015-02-23%20at%2010.22.01%20AM.png)
##[morris.js](http://morrisjs.github.io/morris.js/)

###Additional example plots that we might want to emulate are [here](http://rcharts.io/gallery) and [here](https://github.com/mbostock/d3/wiki/Gallery)








##Maps
---

For repos and orgs, we may want to make a map of the users.  We'd need to use an additional API to extract a lat-long. Once we have the relevant geo data, we can make a map.

Our preferred library:

- [leaflet](http://leafletjs.com/)

[Quick Start guide is here](http://leafletjs.com/examples/quick-start.html)

![leaflet](http://cl.ly/image/0N0P2q3K1A1L/Image%202015-02-23%20at%2010.23.11%20AM.png)