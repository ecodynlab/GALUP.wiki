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