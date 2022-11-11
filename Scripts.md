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

## 04_Time_Series_Analysis ##

    var ST_DATE = '2016-01-01'; // Set start date
    var EN_DATE = '2017-01-01'; // Set end date

    // select image collection to use, for example, Landsat 8
    var l8 = ee.ImageCollection('LANDSAT/LC08/C01/T1_SR'); 
    // choose coordinates within Ghana of a region of interest to create a rectangle,
    // This polygon will be the boundary around which the image collection is clipped,
    // Feel free to enter your own coordinates, or draw a region using the drawing tools.
    var xMin1 = -0.25;
    var yMin1 = 7.45;
    var xMax1 = -0.26;
    var yMax1 = 7.46;

    /** Other regions to look at:
    var xMin2 = -1.55;
    var yMin2 = 10.55;
    var xMax2 = -1.56;
    var yMax2 = 10.56;

    var xMin3 = -2.25;
    var yMin3 = 6.55;
    var xMax3 = -2.26;
    var yMax3 = 6.56;
    **/

    var REG_GH = ee.Geometry.Rectangle([xMin1, yMin1, xMax1, yMax1]); // Create variable "REG_GH" to store this geometry,

    //// Get image collection for Landsat 8, filter by region, filter by date, filter by cloud cover
    var imgCol = ee.ImageCollection(l8
      .filterBounds(REG_GH)
      .filterDate(ST_DATE, EN_DATE)
    )


    //create a function to add an NDVI band to an image collection
    var addNDVI = function(image) {
    var ndvi = image.normalizedDifference(['B5', 'B4']).rename('NDVI');
    return image.addBands(ndvi);
    };


    var withNDVI = imgCol.map(addNDVI); //map the NDVI function onto the image collection to add NDVI band

    var ndvi = withNDVI.select('NDVI');

    // Display the result.
    //var visParams = {bands: ['B4', 'B3', 'B2'], max: 0.3};
    var ndviParams = {min: -1, max: 1, palette: ['blue', 'white', 'green']};
    Map.addLayer(ndvi, ndviParams, 'Greenest pixel composite');
    Map.centerObject(REG_GH,6)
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


## 05_Linear_Fit ##
    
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


## 06_LULC_Classification ##

    // Find and load the Dynamic World classification for a
    // specific Sentinel-2 image.

    // Define the variables containing the start date,
    // end date, and coordinates of a location.
    var startDate = '2022-03-01';
    var endDate = '2022-04-01';


    // Apply filters on the Sentinel-2 L1C collection
    // Dynamic World classification is available only for scenes
    // with < 35% Cloud Cover, so also apply a metadata filter.
    var s2 = ee.ImageCollection('COPERNICUS/S2_SR')
         .filterDate(startDate, endDate)
         .filterBounds(geometry)
         .filter(ee.Filter.lt('CLOUDY_PIXEL_PERCENTAGE', 35));
    var projection = s2.first().select('B1').projection();
    print(projection.crs());
    // Call .first() to extract a single image.
    var s2Image = ee.Image(s2.mosaic()).clip(geometry);
    var s2VisParams = {bands: ['B4', 'B3', 'B2'], min: 0, max: 3000};

    Map.centerObject(geometry);
    Map.addLayer(s2Image, s2VisParams, 'Sentinel-2 Image');

    // Find the matching classified image in the 



    var dw = ee.ImageCollection('GOOGLE/DYNAMICWORLD/V1')
         .filterDate(startDate, endDate)
         .filterBounds(geometry)
    var dwImage = ee.Image(dw.mosaic()).clip(geometry);
    print('DW ee.Image', dwImage);

    // Visualize the classified image using the label band.
    var classification = dwImage.select('label');
    var dwVisParams = {
      min: 0,
      max: 8,
      palette: ['#419BDF', '#397D49', '#88B053', '#7A87C6',
        '#E49635', '#DFC35A', '#C4281B', '#A59B8F', '#B39FE1']
    };

    Map.addLayer(classification, dwVisParams, 'Classified Image');

    // Create a Probability Hillshade Visualization.
    var probabilityBands = [
        'water', 'trees', 'grass', 'flooded_vegetation', 'crops',
        'shrub_and_scrub', 'built', 'bare', 'snow_and_ice'
        ];

## 07_Change_Detection
    Map.centerObject(geometry);
    var s2_before_coll = ee.ImageCollection('COPERNICUS/S2_SR')
         .filterDate('2019-03-01', '2019-04-01')
         .filterBounds(geometry)
         .filter(ee.Filter.lt('CLOUDY_PIXEL_PERCENTAGE', 35));
     
    var s2_after_coll = ee.ImageCollection('COPERNICUS/S2_SR')
         .filterDate('2022-03-01', '2022-04-01')
         .filterBounds(geometry)
         .filter(ee.Filter.lt('CLOUDY_PIXEL_PERCENTAGE', 35));
     
    var s2_before = s2_before_coll.mosaic().clip(geometry);
    var s2_after = s2_after_coll.mosaic().clip(geometry);

    var dw_before_coll = ee.ImageCollection('GOOGLE/DYNAMICWORLD/V1')
         .filterDate('2019-03-01', '2019-04-01')
         .filterBounds(geometry);
     
    var dwVisParams = {
      min: 0,
      max: 8,
      palette: ['#419BDF', '#397D49', '#88B053', '#7A87C6',
        '#E49635', '#DFC35A', '#C4281B', '#A59B8F', '#B39FE1']
     };

     
    var dw_after_coll = ee.ImageCollection('GOOGLE/DYNAMICWORLD/V1')
         .filterDate('2022-03-01', '2022-04-01')
         .filterBounds(geometry);
     
    var dw_before = dw_before_coll.mosaic().clip(geometry);
    var dw_after = dw_after_coll.mosaic().clip(geometry);

    var class_before = dw_before.select('label');
    var class_after = dw_after.select('label');

    Map.addLayer(s2_before,{bands:['B4','B3','B2'],min:0,max:3000},'S2_before');
    Map.addLayer(s2_after,{bands:['B4','B3','B2'],min:0,max:3000},'S2_after');
    Map.addLayer(class_before,dwVisParams,'LULC_before');
    Map.addLayer(class_after,dwVisParams,'LULC_after');

    var builtup_before = dw_before.select('built');
    var builtup_after = dw_after.select('built');

    var new_builtup = builtup_before.lt(0.25).and(builtup_after.gt(0.60));
    var new_builtup = new_builtup.updateMask(new_builtup);

    Map.addLayer(new_builtup,{min:0,max:1,palette:['white','red']},'new_builtup');

    
## 08_Exercise_0

    /** DEFINING START AND END DATES FOR IMAGE SEARCH (SELECT TIME PERIODS THAT YOU WANT THE DATA FOR) **/
    // Dates are in the format YYYY-MM-DD
    var ST_DATE = 'Year-Month-Day'; // Start date
    var EN_DATE = 'Year-Month-Day'; // End date

    /** A REGION HAS ALREADY BEEN DEFINED IN THIS EXERCISE **/
    // For other purposes, a polygon can be drawn in any interest area to get results.

    /** SELECTING IMAGES LANDSAT PRODUCTS**/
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
      bands: ['B4', 'B5', 'B3'],
      min: 100, // Value in the satellite image to translate to darkest pixel in display (0)
      max: 3500, //Value in the satellite image to translate to brightest pixel in display (255)
      gamma: 1.5, //gamma correction factor controls the brightness
    };

    //parameters for Landsat 8
    var visParams08 = { 
      bands: ['B5', 'B6', 'B4'],
      min: 0, //Value to map to 0
      max: 3000, //Value to map to 255
      gamma: 1.4, //gama correction factor controls the brightness
    };

    // Display of filtered images within within the search parameters
    Map.centerObject(geometry, 9); //Center the map at the region of interest
    // Add image for each satellite to the map
    Map.addLayer(IMG_L5,visParams57,'Landsat 5'); 
    Map.addLayer(IMG_L7,visParams57,'Landsat 7');
    Map.addLayer(IMG_L8,visParams08,'Landsat 8');


