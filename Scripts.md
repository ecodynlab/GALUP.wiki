## 01_search_and_display ##

    /** START AND END DATES (SELECT TIME PERIODS THAT YOU WANT THE DATA FOR) **/
    // Dates are specified in the format YYYY-MM-DD
    var ST_DATE = '2017-12-01'; // Start date
    var EN_DATE = '2018-03-01'; // End date
    
    /** CREATE A GEOMETRIC REGION OF INTEREST WITH COORDINATES **/
    //Comment this out for Exercise 1 and draw a polygon
    //Format means [xmin, ymin, xmax, ymax]
    //var geometry = ee.Geometry.Rectangle([-1.60, 10.30, -1.30, 10.60]); //rectangle in Northeastern Ghana
    
    /** LANDSAT PRODUCTS **/
    var IMG_L5 = 'LANDSAT/LT05/C01/T1_SR'; //use for years between 1984 and 2012
    var IMG_L7 = 'LANDSAT/LE07/C01/T1_SR'; //use for years between 1999 and 2021
    var IMG_L8 = 'LANDSAT/LC08/C01/T2_SR'; // use for years between 2014 and 2021
    
    // Select image product, filter by region, filter by date, filter by cloud cover
    var IMG_L5=ee.ImageCollection(IMG_L5)
      .filterBounds(geometry) //Filter image footprints to those that intersect rectangle
      .filterDate(ST_DATE, EN_DATE) // Filter images to dates we require
      .filterMetadata('CLOUD_COVER','less_than',70) // Filter images to ones with less than 70% cloud cover
      .map(function(image){return image.clip(geometry)}) // Clip images to rectangle
      .median() //Take the median image in the data collection
      ;
    print(IMG_L5); // The print statement displays the content of the collection in the console, use this to inspect what is going on
    
    var IMG_L7=ee.ImageCollection(IMG_L7)
      .filterBounds(geometry) //Filter image footprints to those that intersect rectangle
      .filterDate(ST_DATE, EN_DATE) // Filter images to dates we require
      .filterMetadata('CLOUD_COVER','less_than',70) // Filter images to ones with less than 20% cloud cover
      .map(function(image){return image.clip(geometry)}) // Clip images to rectangle
      .median() //Take the median of all pixel values in the image collection
      ;
    print(IMG_L7);
    
    var IMG_L8=ee.ImageCollection(IMG_L8)
      .filterBounds(geometry) //Filter image footprints to those that intersect rectangle
      .filterDate(ST_DATE, EN_DATE) // Filter images to dates we require
      .filterMetadata('CLOUD_COVER','less_than',70) // Filter images to ones with less than 20% cloud cover
      .map(function(image){return image.clip(geometry)}) // Clip images to rectangle
      .median() //Take the median of all pixel values in the image collection
      ;
    print(IMG_L8);
    
    // Set up visualization parameters for showing image in map below
    //parameters for Landsat 5 and 7
    var visParams57 = { 
      bands: ['B4', 'B3', 'B2'],
      min: 100, // Value in the satellite image to translate to darkest pixel in display (0)
      max: 3500, //Value in the satellite image to translate to brightest pixel in display (255)
      gamma: 1.5, //gamma correction factor controls the brightness
    };
    
    //parameters for Landsat 8
    var visParams08 = { 
      bands: ['B5', 'B4', 'B3'],
      min: 0, //Value to map to 0
      max: 3000, //Value to map to 255
      gamma: 1.4, //gamma correction factor controls the brightness
    };
    
    Map.centerObject(geometry, 9); //Center the map at the region of interest
    // Add image for each satellite to the map
    Map.addLayer(IMG_L5,visParams57,'Landsat 5'); 
    Map.addLayer(IMG_L7,visParams57,'Landsat 7');
    Map.addLayer(IMG_L8,visParams08,'Landsat 8');
    
    //Export the image to Google Drive by clicking 'Run' in task bar
    Export.image.toDrive({ 
      image: IMG_L5,
      description: 'landsat5',
      scale: 30,
      region: geometry,
      maxPixels: 1000000000 //default value of maximum pixels
      //if image size is too large, maxPixels may need to be increased
    });
    Export.image.toDrive({ //This will expore the image to Google Drive once run in task bar
      image: IMG_L7,
      description: 'landsat7',
      scale: 30,
      region: geometry,
      maxPixels: 1000000000 //default value of maximum pixels
    });
    Export.image.toDrive({ 
      image: IMG_L8,
      description: 'landsat8',
      scale: 30,
      region: geometry,
      maxPixels: 1000000000 //1000000000 //default value of maximum pixels
    });
## 02_image_indices_environmental_data ##
    
    /** ############################### DEFAULTS  ############################### **/
    
    // REGION OF INTEREST
    var REG_GH = geometry;
    // NOTE: we are overwriting the variable "geometry" imported above with this variable. 
    //       ...doing this allows you to potentially use another geometry, say, built using coordinates like this:
    /**
    var xMin1 = -0.25;
    var yMin1 = 7.45;
    var xMax1 = -0.26;
    var yMax1 = 7.46;
    var REG_GH = ee.Geometry.Rectangle([xMin1, yMin1, xMax1, yMax1]);
    **/
    
    
    // SET IMAGE SOURCES
    var IMG_L5 = 'LANDSAT/LT05/C01/T1_SR';  // FOR 2000 - 2012
    var IMG_L7 = 'LANDSAT/LE07/C01/T1_SR';  // FOR 2000 - 2012
    var IMG_L8 = 'LANDSAT/LC08/C01/T1_SR';  // FOR 2017 - Present
                                            // Remember, the bands of Landsat 5 and 7 are not the same as Lansat 8
    
    // SET IMAGE ATTRIBUTES
    // var MAXCLOUDTHRESH = 50;             // We won't be using this, we will develop a cloud mask instead
    var YEAR1 = 2000;
    var YEAR2 = 2010;
    
    // SET DATES OF INTEREST
    var ST_DATE = YEAR1+'-01-01';           // Note, the variable YEAR is defined above 
    var EN_DATE = YEAR2+'-12-31';           // Note, the variable YEAR is defined above
    
    
    /** ############################### DEFINE FUNCTIONS ############################### **/
    
    // RENAMING BANDS [This is a 'helper function' that will allow us to work across all Landsat functions, see in-class discussion]
    // This function gets us images for out start and end dates, clips them to the region, applies cloud masks, and renames bands.
    // ...Notice that this is exactly the same as for exercise 1, just a few more lines to help regularize band names.
    var getLSAT = function(imgColl,REG_GH,stDate,enDate) {
        var IMG_SR=ee.ImageCollection(imgColl)
        .filterDate(stDate, enDate)                                                   // Filter images to dates we require
        .filterBounds(REG_GH)                                                         // Filter image footprints by region
        .map(function(image){return image.clip(REG_GH)})                              // Clip images to region
        .map(cloudMask)                                                               // Mask clouds using the 'cloudMask' function
                                                                                      // NEW: Rename bands to harmonize across sensors
        .select(['B1','B2','B3','B4','B5','B6','B7','pixel_qa']);                     // Note: These are standard band names in all Landsat products
        var bNames = ['blu','grn','red','nir','sw1','t1','sw2','pixel_qa'];           // ... we create 'new' band names for Landsat 5 and 7
        if (imgColl == 'LANDSAT/LC08/C01/T1_SR')                                      // ... if we're looking at Landsat 8 though 
        {
          bNames = ['ubl','blu','grn','red','nir','sw1','sw2','pixel_qa'];            // ... we add in the corresponding new names (note ultra-blue, and changes in the thermal and swir2 bands)
        }
        var IMG_RN=IMG_SR.select(['B1','B2','B3','B4','B5','B6','B7','pixel_qa'],bNames); // ... we finally extract the only ones we want and rename them to the new names.
        return IMG_RN;                                                                // Return the image collection with the renamed bands
    };
    
    // MASKING CLOUDS
    var cloudMask = function(image) {
      var qa = image.select('pixel_qa');
      var cloud = qa.bitwiseAnd(1 << 5)
                        .and(qa.bitwiseAnd(1 << 7))
                        .or(qa.bitwiseAnd(1 << 3));
      var mask2 = image.mask().reduce(ee.Reducer.min());
      return image.updateMask(cloud.not()).updateMask(mask2);
      };
    
    // GETTING INDICES (see other indices at the end of the script)
    var getNDVI = function(image) {
      var nir = image.select('nir');                                                  // Select the band called 'nir'
      var red = image.select('red');                                                  // Select the band called 'red'
      var ind = (nir.subtract(red)).divide(nir.add(red));                             // Divide the difference of the two with the sum of the two
      var ret = ind.copyProperties({source: image,properties: ['system:time_start']});// Copy over the timestamp of the image (for later use)
      return ret;                                                                     // Return the index
      };
    
    // OTHER EQUIVALENT TECHNIQUES
    /**
    var getNDVI = function(image) {
      var ind = image.normalizedDifference(['nir', 'red']).rename('NDVI');
      var ret = ind.copyProperties({source: image,properties: ['system:time_start']});
      return ret;
      };
    
      // ...OR
    
    var getNDVI = function(image){
      var ind = image.expression('(nir-red)/(nir+red)',{'nir':image.select('nir'),'red':image.select('red')}
      var ret = ind.copyProperties({source: image,properties: ['system:time_start']});
      return ret;
      };
    **/
    
    /** ############################### PROCESS ############################### **/
    
    // Select image product, filter by region, filter by date, filter by cloud cover
    /** 
    // THIS IS HOW WE WERE DOING IT IN THE PAST...
    var IMG_LT=ee.ImageCollection(IMG_L7)
      .filterBounds(REG_GH)                                           // Filter image footprints to those that intersect rectangle
      .filterDate(ST_DATE, EN_DATE)                                   // Filter images to dates we require
      //.filterMetadata('CLOUD_COVER','less_than',CLOUD_COVER)        // Filter images to ones with less than 70% cloud cover
      .map(function(image){return image.clip(geometry)})              // Clip images to rectangle
      .map(cloudMask)                                                 // Apply cloud mask function
      ;
    print(IMG_LT);                                                    // Inquire the image collection
    var MED_LT = IMG_LT.median();                                     // Get median of the image collection
    print(MED_LT); // The print statement displays the content of the collection in the console, use this to inspect what is going on
    
    // NOW, WE WILL SIMPLY CALL THE HELPER FUNCTION
    **/
    
    // var IMG_L5 = 'LANDSAT/LT05/C01/T1_SR';  // FOR 2000 - 2012     // For reference from above
    // var IMG_L7 = 'LANDSAT/LE07/C01/T1_SR';  // FOR 2000 - 2012
    // var IMG_L8 = 'LANDSAT/LC08/C01/T1_SR';  // FOR 2017 - Present
    
    var IMG_LT = getLSAT(IMG_L5, REG_GH, ST_DATE, EN_DATE);           // Alternative formulation that renames bandnames
    print(IMG_LT);                                                    // Inquire the image collection
    var MED_LT = IMG_LT.median();                                     // Get median of the image collection
    print(MED_LT); // The print statement displays the content of the collection in the console, use this to inspect what is going on
    
    // GET NDVI
    var IMG_IND=IMG_LT.map(getNDVI);                                        // Apply the image index function [CHANGE THIS TO GET ANOTHER INDEX]
    print(IMG_IND);                                                   // Inquire the image collection
    var MED_IND = IMG_IND.median();                                   // Get median of the image indices
    print(MED_IND); // The print statement displays the content of the collection in the console, use this to inspect what is going on
    
    /** ############################### VISUALIZE ############################### **/
    
    // Visualization parameters are now common for Landsat 5, 7, and 8
    var visParams = { 
      bands: ['nir', 'red', 'grn'],
      min: 0, //Value to map to 0
      max: 3000, //Value to map to 255
      gamma: 1.4, //gamma correction factor controls the brightness
    };
    
    var visNDVI = { 
      min: -0.4, //Value to map to 0
      max: 0.4, //Value to map to 255
      palette: ['blue', 'white', 'green'],
    };
    
    
    Map.centerObject(REG_GH, 9);                      //Center the map at the region of interest
    Map.addLayer(MED_LT,visParams,'Landsat'); // Add image to the map
    Map.addLayer(MED_IND,visNDVI,'NDVI'); // Add image to the map
    
    /** ############################### PLOT TIME SERIES ############################### **/
    
    var chart =
        ui.Chart.image                              // Initiate image                                 
            .series({                               // Start defining series to plot
              imageCollection: IMG_IND,             // Image collection to extract from
              region: REG_GH,                       // Region to average over
              reducer: ee.Reducer.mean(),           // Aggregating operation to use
              scale: 1000,                          // Aggregation scale
              //xProperty: 'system:time_start'
            })
            .setSeriesNames(['NDVI'])               // Plotting parameters
            .setOptions({
              title: 'Average Vegetation Index Value by Date',
              hAxis: {title: 'Date', titleTextStyle: {italic: false, bold: true}},
              vAxis: {
                title: 'Vegetation index',
                titleTextStyle: {italic: false, bold: true}
              },
              lineWidth: 4,
              maxPixels: 1e11,
              colors: ['e37d05', '1d6b99'],
              curveType: 'function'
              
            });
    print(chart);
    
    /** ############################### OTHER ENVIRONMENTAL DATA ############################### **/
    
    // ######### LAND SURFACE ELEVATION
    var SRTM=ee.Image("CGIAR/SRTM90_V4")
        .select('elevation')  
        .clip(geometry)
        ;
    
    var visSRTM = { 
      min: 0,  //Value to map to 0
      max: 800, //Value to map to 255
      palette: ['blue', 'white', 'green'],
    };
    Map.addLayer(SRTM,visSRTM,'SRTM Elevation'); // Add image to the map
    
    // ######### LAND SURFACE TEMPERATURE
    var lsTemp=ee.ImageCollection("MODIS/006/MOD11A1")
        .filterDate(ST_DATE, EN_DATE)                                   // Filter images to dates we require
        .filterBounds(REG_GH)                                           // Filter image footprints to those that intersect rectangle
        .map(function(image){return image.clip(geometry)})              // Clip images to rectangle
        .select('LST_Day_1km')
      ;
    var tempMean=lsTemp.mean();
    
    var visTEMP = { 
      min: 15300,  //Value to map to 0
      max: 15400, //Value to map to 255
      //palette: ['blue', 'white', 'orange'],
    };
    Map.addLayer(tempMean,visTEMP,'LST'); // Add image to the map
    
    var chart =
        ui.Chart.image
            .series({
              imageCollection: lsTemp,
              region: REG_GH,
              reducer: ee.Reducer.mean(),
              scale: 1000,
              //xProperty: 'system:time_start'
            })
            .setSeriesNames(['Land Surface Temperature'])
            .setOptions({
              title: 'Land Surface Temperature by Date',
              hAxis: {title: 'Date', titleTextStyle: {italic: false, bold: true}},
              vAxis: {
                title: 'LST',
                titleTextStyle: {italic: false, bold: true}
              },
              lineWidth: 1,
              maxPixels: 1e11,
              colors: ['e37d05', '1d6b99'],
              curveType: 'function'
              
            });
    print(chart);
    
    
    /** ############################### IMAGE INDEX FUNCTIONS ############################### **/
    
    /** Other indices
      var evi = image.expression(
        '2.5 * ((NIR - Red) / (NIR + 6.0 * Red - 7.5 * Blue + 1))', {'NIR': image.select('nir'),'Red': image.select('red'),'Blue': image.select('blu')}
        );
      var ndvi = image.expression(
        '((NIR - Red) / (NIR + Red))', {'NIR': image.select('nir'),'Red': image.select('red')}
        );
      var msavi = image.expression(
      'MSAVI = (1/2)*(2*(NIR+1)-sqrt((2*NIR+1)**2-8*(NIR-Red)))',{'NIR': image.select('nir'),'Red': image.select('red')}
      );
      var savi = image.expression(
      'SAVI = ((NIR - Red) / (NIR + Red + 0.5)) * (1 + 0.5)',{'NIR': image.select('nir'),'Red': image.select('red')}
      );
      var vari = image.expression(
      'VARI = (Green - Red)/ (Green + Red - Blue)',{'Green': image.select('grn'),'Red': image.select('red'),'Blue': image.select('blu')  }
      );
      var ndsi = image.expression(
      'NDSI = (Green - SWIR) / (Green + SWIR)',{
          'Green': image.select('grn'),'SWIR': image.select('sw1')}
      );
      var mndwi = image.expression(
      'NDSI = (Green - SWIR) / (Green + SWIR)',{'Green': image.select('grn'),'SWIR': image.select('sw2')}
      );
      var ndmi = image.expression(
      'NDMI = (NIR - SWIR1)/(NIR + SWIR1)',{'NIR': image.select('nir'),'SWIR1': image.select('sw1')}
      );
      var msi = image.expression(
      'MSI = (NIR - SWIR) / (NIR+ SWIR)',{'NIR': image.select('nir'),'SWIR': image.select('sw1')}
      );
      var ndbi = image.expression(
      'NDBI = (SWIR - NIR) / (SWIR + NIR)',{'NIR': image.select('nir'),'SWIR': image.select('sw1')}
      );
    
    **/

## 03_Time_Series_Analysis_Example ##

	var ST_DATE = '2015-10-19'; // Set start date
	var EN_DATE = '2022-10-19'; // Set end date

	// select image collection to use, for example, MODIS
	var MOD13Q1 = ee.ImageCollection("MODIS/061/MOD13Q1"); 
	// choose coordinates within Ghana of a region of interest to create a rectangle,
	// This polygon will be the boundary around which the image collection is clipped,
	// Feel free to enter your own coordinates, or draw a region using the drawing tools.

	var REG_GH = geometry; // Create variable "REG_GH" to store this geometry,

	//// Get image collection for MODIS NDVI, filter by region and date,
	var imgNDV = ee.ImageCollection(MOD13Q1)
	  .filterDate(ST_DATE, EN_DATE)
	  .filterBounds(REG_GH)
	  .map(function(image){return image.clip(REG_GH)})
	;

	//// Get image collection for MODIS PET, filter by region and date,
	var imgPET = ee.ImageCollection("MODIS/006/MOD16A2")
	  .filterDate(ST_DATE, EN_DATE)
	  .filterBounds(REG_GH)
	  .map(function(image){return image.clip(REG_GH)})
	;

	print(imgNDV);
	print(imgPET);

	var NDV = imgNDV.select('NDVI');
	var PET = imgPET.select('PET');

	// Display the result.
	var ndvParams = {min: 2000, max: 9000, palette: ['blue', 'white', 'green']};
	var petParams = {min: 500, max: 600, palette: ['blue', 'white', 'green']};
	Map.addLayer(NDV.first(), ndvParams, 'Latest NDVI');
	Map.addLayer(PET.first(), petParams, 'Latest PET');
	Map.centerObject(REG_GH,10);
	// Inspect the images selected in the Console to the right
	print("done");

	// Define the charts and print them to the console.
	var chart =
		ui.Chart.image
		.series({
		  imageCollection: NDV,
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

	var chart =
		ui.Chart.image
		.series({
		  imageCollection: PET,
		  region: REG_GH,
		  reducer: ee.Reducer.mean(),
		  scale: 1000,
		  xProperty: 'system:time_start'
		})
		.setSeriesNames(['PET'])
		.setOptions({
		  title: 'Average PET by Date',
		  hAxis: {title: 'Date', titleTextStyle: {italic: false, bold: true}},
		  vAxis: {
			title: 'PET (x 0.1)',
			titleTextStyle: {italic: false, bold: true}
		  },
		  lineWidth: 5,
		  maxPixels: 1e11,
		  colors: ['e37d05', '1d6b99'],
		  curveType: 'function'
		  
		});
	print(chart);


## 04_Time_Series_Linear_Fit ##
    
    	// SETUP WORKSPACE

	// Define geometry by drawing a box on an area of interest (try an entire country.)
	var REG_GH=geometry;

	// Define Start and end dates. Make these large so we can see change
	var ST_DATE='1979-01-01';
	var EN_DATE='2020-01-01';

	// FUNCTIONS
	// ...Add a 'time band' to the image.
	var createTimeBand = function(image) {
	// Scale milliseconds by a large constant to avoid very small slopes
	// in the linear regression output.
	  return image.addBands(image.metadata('system:time_start').divide(31536e6));
	};

	// GET DATA
	// ...ERA5 Temperature
	var ERA5_temp = ee.ImageCollection("ECMWF/ERA5/MONTHLY")
	  .filterBounds(REG_GH)
	  .map(function(image){return image.clip(REG_GH)})
	  .filterDate(ST_DATE, EN_DATE)
	  .select('mean_2m_air_temperature')
	  .map(createTimeBand);

	// ...ERA5 Precipitation
	var ERA5_rain = ee.ImageCollection("ECMWF/ERA5/MONTHLY")
	  .filterBounds(REG_GH)
	  .map(function(image){return image.clip(REG_GH)})
	  .filterDate(ST_DATE, EN_DATE)
	  .select('total_precipitation')
	  .map(createTimeBand);

	// Reduce the collection with the linear fit reducer.
	// Independent variable are followed by dependent variables.
	var linearFitTemp = ERA5_temp.select(['system:time_start', 'mean_2m_air_temperature'])
	  .reduce(ee.Reducer.linearFit());
	var linearFitRain = ERA5_rain.select(['system:time_start', 'total_precipitation'])
	  .reduce(ee.Reducer.linearFit());

	// Display the results. 
	Map.centerObject(REG_GH,9);
	Map.addLayer(linearFitTemp.select('scale'),{min:0.008, max:0.030},'fit_temp');
	Map.addLayer(linearFitRain.select('scale'),{min:-0.0008, max:-0.00006},'fit_rain');

	// Generate a histogram so you can adjust visualization parameters. 
	var histogram = ui.Chart.image.histogram({
	  image: linearFitRain.select('scale'),
	  region: REG_GH,
	  scale: 30000,
	  minBucketWidth: 0.00001

	});
	histogram.setOptions({
	  title: 'Histogram of linearFitRain'
	});
	print(histogram);

	var histogram = ui.Chart.image.histogram({
	  image: linearFitTemp.select('scale'),
	  region: REG_GH,
	  scale: 30000,
	  minBucketWidth: 0.00001 

	 });
	histogram.setOptions({
	  title: 'Histogram of linearFitTemp'
	});
	print(histogram);


## 05_Basic_Deforestation_Assessment ##

## 06_Flood_Damage_Assessment ##
    
## 07_Multiyear_Landcover_Change ##

	/*
	Adapted from code by Ujaval Gandhi, https://spatialthoughts.com/.
	https://spatialthoughts.com/2020/06/19/calculating-area-gee/
	*/

	// Get the MODIS Yearly 500m Landcover Collection
	var modisLandcover = ee.ImageCollection("MODIS/006/MCD12Q1");
	// Filter the collection to 2020 product
	var filtered = modisLandcover.filter(ee.Filter.date('2020-01-01', '2020-12-31'));
	// The filtered collection has 1 classified image for 2020
	// We can call .first() to get that element and cast it to an image
	var landcover2018 = ee.Image(filtered.first());
	// Each year's image contains multiple bands with different classification scheme
	// We pick the band 'LC_Type1' for this example and extract it.
	var classified = landcover2018.select('LC_Type1');
	// There are 17 classes in the scheme as described in https://developers.google.com/earth-engine/datasets/catalog/MODIS_006_MCD12Q1
	// We pick the color associated with each class from the documentation and create a palette
	var palette = ['05450a',	'086a10', '54a708', '78d203', '009900', 'c6b044','dcd159', 'dade48', 'fbff13', 'b6ff05', '27ff87', 'c24f44', 'a5a5a5', 'ff6d4c','69fff8', 'f9ffa4', '1c0dff'];
	// Visualize the classified image
	//Map.addLayer(classified, {min:1, max:17, palette: palette}, 'MODIS Landcover 2018');

	// We will use GAUL Administrative Boundaries dataset that is available in Earth Engine catalog
	// This is a Admin2 dataset with boundaries upto district/county level

	// We will us Ghana as an example
	var GAUL = ee.FeatureCollection("FAO/GAUL_SIMPLIFIED_500m/2015/level2");
	var Block = GAUL.filter(ee.Filter.eq('ADM1_NAME', 'Ashanti'));
	//print(Block);

	// Clip the classified image to the state boundary
	var TMPLandcover = classified.clip(Block);
	Map.addLayer(TMPLandcover, {min:1, max:17, palette: palette}, 'Landcover 2020');

	// Visualize the district boundaries for the state
	var styleParams = {
	  fillColor: '00000000',
	  color: '00909F',
	  width: 2.0,
	};
	var BlockVis=Block.style(styleParams);
	Map.addLayer(BlockVis,{}, 'Admin1 Boundaries');

	// Area Calculation for Images (Single Class)
	// If the image contains values 0 or 1, we can calculate the total area using reduceRegion() function
	// Let's select the pixels classified as 'Urban Areas' and calculate total urban area in the state
	// The classification scheme used here assigned value 13 for Urban and Built-up Lands
	var urban = TMPLandcover.eq(13);
	// The result of .eq() operation is a binary image with pixels values of 1 where the condition matched and 0 where it didn't
	Map.addLayer(urban, {min:0, max:1, palette: ['grey', 'blue']}, 'Built-Up');

	// Area calculation for images is done using the ee.Image.pixelArea() function
	// This function creates an image where each pixel's value is the area of the pixel
	// We multiply this pixel area image with our image.
	// Since our image has only 0 and 1 pixel values, the urban pixels will have values equal to their area
	var areaImage = urban.multiply(ee.Image.pixelArea());
	// Now that each pixel for built-up class in the image has the value equal to its area,
	// we can sum up all the values in the state to get the total built-up area.

	var area = areaImage.reduceRegion({
	  reducer: ee.Reducer.sum(),
	  geometry: Block.geometry(),
	  scale: 500,
	  maxPixels: 5e10
	  });

	// The result of the reduceRegion() function is a dictionary with the key being the band name.
	// We can extract the area number and convert it to square kilometers
	var urbanAreaSqKm = ee.Number(area.get('LC_Type1')).divide(1e6);//.round()
	print(urbanAreaSqKm);

	// How do you do the same for all classes?
	// We use a 'Grouped Reducer'
	// https://developers.google.com/earth-engine/reducers_grouping
	// Take the ee.Image.pixelArea() object and add the classified image as a new band
	// This band will be used by the grouped reduced to categorize the results

	var areaImage = ee.Image.pixelArea().addBands(TMPLandcover);
	print(areaImage);

	var areas = areaImage.reduceRegion({
		  reducer: ee.Reducer.sum().group({
		  groupField: 1,
		  groupName: 'class',
		}),
		geometry: Block.geometry(),
		scale: 500,
		maxPixels: 1e10
		}); 
	print(areas);

	var classAreas = ee.List(areas.get('groups'));
	print(classAreas); // This is stored in a weird GEE way, we need to flatten it, and make sure LCs are strings, and areas are numbers

	var classAreaLists = classAreas.map(function(item){           // For each item
	  var areaDict = ee.Dictionary(item);                         // Consider every item is a dictionary
	  var classList = ee.Number(areaDict.get('class')).format();  // Get the class value, convert to string
	  var areaList = ee.Number(areaDict.get('sum')).divide(1e6);  // Get the area value, convert to number
	  return ee.List([classList,areaList]);                       // Return back after packing results into a string
	});
	var outDict = ee.Dictionary(classAreaLists.flatten());        // Repack into dictionary
	var outDict = outDict.set('YEAR',2020).set('AREA','Kumasi');  // Add in the information for year and area
	print(outDict);                                               // Inspect to see areas

	// Now we do this for all years
	// We wrap the entire thing into a function we can 'map' over years

	var getClassesByYear = function(year){
	  // Get imagery
	  var ST_DATE=ee.Date.fromYMD(year, 1, 1);                    // Start date
	  var EN_DATE=ST_DATE.advance(1,'year');                      // End date (NOTE: How the year is advanced)
	  var modisLandcover = ee.ImageCollection("MODIS/006/MCD12Q1")// Get MODIS Landcover
		.filter(ee.Filter.date(ST_DATE,EN_DATE))                  // ...filter by start and end dates
		.first().select('LC_Type1')                               // ...select LC type
		.clip(Block);                                             // ...clip to our region

	  var districtAreas = Block.map(function(feature){
		// Start calculating areas
		var areaImage = ee.Image.pixelArea().addBands(modisLandcover);// Create PixelArea image, add LCband to it
		var areas = areaImage.reduceRegion({                        // Sum by geometries
		  reducer: ee.Reducer.sum().group({groupField: 1,groupName: 'class'}),
		  geometry: feature.geometry(),
		  scale: 500,
		  maxPixels: 1e10
		  }); 

		// Clean up output
		var classAreas = ee.List(areas.get('groups'));
		var classAreaLists = classAreas.map(function(item){           // For each item
		  var areaDict = ee.Dictionary(item);                         // Consider every item is a dictionary
		  var classList = ee.Number(areaDict.get('class')).format();  // Get the class value, convert to string
		  var areaList = ee.Number(areaDict.get('sum')).divide(1e6);  // Get the area value, convert to number
		  return ee.List([classList,areaList]);                       // Return back after packing results into a string
		  });
		var newDict = ee.Dictionary(classAreaLists.flatten());        // Repack into dictionary
		var areaName= feature.get('ADM2_NAME');                       // Get the name of the district
		return ee.Feature(feature.geometry(),                         // Set the year and district name
		newDict.set('YEAR',ee.Number(year).format('%d')).set('AREA',areaName)); 
		});
	  return districtAreas;                                           // Return district areas for this year
	};

	// HERE's WHERE YOU RUN IT
	var LCyears = ee.List.sequence(2010,2020);                        // Create list of years
	var outTable=LCyears.map(getClassesByYear);                       // Run it for the area of interest

	// Flatten output
	var districtAreasByYear = ee.FeatureCollection(outTable).flatten();
	print(districtAreasByYear);

	// Set Output Fields to ensure all LCs are represented
	var classes = ee.List.sequence(1, 17);
	var outputFields = ee.List(['AREA', 'YEAR']).cat(classes).getInfo();
	// Export the results as a CSV file
	Export.table.toDrive({
		collection: districtAreasByYear,
		description: 'class_area_by_district_by_year',
		folder: 'LT',
		fileNamePrefix: 'class_area_by_district_by_year',
		fileFormat: 'CSV',
		selectors: outputFields
		});


