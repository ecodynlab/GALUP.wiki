## 01_search_and_display ##

/** START AND END DATES (SELECT TIME PERIODS THAT YOU WANT THE DATA FOR) **/ 

var ST_DATE = '2017-12-01';

var EN_DATE = '2018-03-01';

/** LANDSAT PRODUCTS **/

var IMG_L5 = 'LANDSAT/LT05/C01/T1_SR';

var IMG_L7 = 'LANDSAT/LE07/C01/T1_SR';

var IMG_L8 = 'LANDSAT/LC08/C01/T2_SR';

// Select image product, filter by region, filter by date, filter by cloud cover

var IMG_L5=ee.ImageCollection(IMG_L5)

  .filterBounds(geometry) //Filter image footprints to those that intersect rectangle

  .filterDate(ST_DATE, EN_DATE) // Filter images to dates we require

  .filterMetadata('CLOUD_COVER','less_than',70) // Filter images to ones with less than 20% cloud cover

  .map(function(image){return image.clip(geometry)}) // Clip images to rectangle

  .median()

  ;

print(IMG_L5);

var IMG_L7=ee.ImageCollection(IMG_L7)

  .filterBounds(geometry) //Filter image footprints to those that intersect rectangle

  .filterDate(ST_DATE, EN_DATE) // Filter images to dates we require

  .filterMetadata('CLOUD_COVER','less_than',70) // Filter images to ones with less than 20% cloud cover

  .map(function(image){return image.clip(geometry)}) // Clip images to rectangle

  .median()

  ;

print(IMG_L7);

var IMG_L8=ee.ImageCollection(IMG_L8)

  .filterBounds(geometry) //Filter image footprints to those that intersect rectangle

  .filterDate(ST_DATE, EN_DATE) // Filter images to dates we require

  .filterMetadata('CLOUD_COVER','less_than',70) // Filter images to ones with less than 20% cloud cover

  .map(function(image){return image.clip(geometry)}) // Clip images to rectangle

  .median()

  ;

print(IMG_L8);

// Set up visualization parameters for showing image in map below

var visParams57 = {

  bands: ['B4', 'B3', 'B2'],

  min: 0,

  max: 3000,

  gamma: 1.4,

};

var visParams08 = {

  bands: ['B5', 'B4', 'B3'],

  min: 0,

  max: 3000,

  gamma: 1.4,

};

Map.centerObject(geometry, 9);

Map.addLayer(IMG_L5,visParams57,'Landsat 5');

Map.addLayer(IMG_L7,visParams57,'Landsat 7');

Map.addLayer(IMG_L8,visParams08,'Landsat 8');


Export.image.toDrive({

  image: IMG_L5,

  description: 'landsat5',

  scale: 30,

  region: geometry

});

Export.image.toDrive({

  image: IMG_L7,

  description: 'landsat7',

  scale: 30,

  region: geometry

});

Export.image.toDrive({

  image: IMG_L8,

  description: 'landsat8',

  scale: 30,

  region: geometry

});


## 05_time_series ##
var ST_DATE = '2015-01-01';

var END_DATE = '2017-01-01';

// select image collection to use, in this case Landsat 8

var l8 = ee.ImageCollection('LANDSAT/LC08/C01/T1_SR'); 

// choose coordinates within Ghana of a region of interest to create a rectangle

// This polygon will be the boundary around which the image collection is clipped

var xMin1 = -0.25;

var yMin1 = 7.45;

var xMax1 = -0.26;

var yMax1 = 7.46;

var xMin2 = -1.55;

var yMin2 = 10.55;

var xMax2 = -1.56;

var yMax2 = 10.56;

var xMin3 = -2.25;

var yMin3 = 6.55;

var xMax3 = -2.26;

var yMax3 = 6.56;

//var REG_GH = ee.Geometry.Rectangle([xMin1, yMin1, xMax1, yMax1]);

//var REG_GH = ee.Geometry.Rectangle([xMin2, yMin2, xMax2, yMax2]);

var REG_GH = ee.Geometry.Rectangle([xMin3, yMin3, xMax3, yMax3]);


//create a function to add an NDVI band to an image collection

var addNDVI = function(image) {

  var ndvi = image.normalizedDifference(['B5', 'B4']).rename('NDVI');

  return image.addBands(ndvi);

};

//// Get image collection for Landsat 8, filter by region, filter by date, filter by cloud cover

var imgCol = ee.ImageCollection(l8

  .filterBounds(REG_GH)

  .filterDate(ST_DATE, END_DATE)

  )

var withNDVI = imgCol.map(addNDVI); //map the NDVI function onto the image collection to add NDVI band

var ndvi = withNDVI.select('NDVI');

// Display the result.

//var visParams = {bands: ['B4', 'B3', 'B2'], max: 0.3};

var ndviParams = {min: -1, max: 1, palette: ['blue', 'white', 'green']};

Map.addLayer(ndvi, ndviParams, 'Greenest pixel composite');

// Inspect the images selected in the Console to the right

print("done");

// Define the chart and print it to the console.

var chart =

    ui.Chart.image

        .series({

          imageCollection: ndvi,

          region: REG_GH,

          reducer: ee.Reducer.mean(),

          scale: 1000,

          xProperty: 'system:time_start'

        })

        .setSeriesNames(['NDVI'])

        .setOptions({

          title: 'Average Vegetation Index Value by Date for Forest',

          hAxis: {title: 'Date', titleTextStyle: {italic: false, bold: true}},

          vAxis: {

            title: 'Vegetation index (x1e4)',

            titleTextStyle: {italic: false, bold: true}

          },

          lineWidth: 5,

          maxPixels: 1e11,

          colors: ['e37d05', '1d6b99'],

          curveType: 'function'
          
        });

print(chart);