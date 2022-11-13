# 00_Study_and_Compare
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

# 00_Study_and_Compare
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


	// geometry covers Kumasi in the NW to Akuntam in the SE
	var REG_GH=geometry;

	/** START AND END DATES for assessment**/ 
	var PRE_ST_DATE = '2000-01-01';
	var PRE_EN_DATE = '2002-12-31';

	var POS_ST_DATE = '2020-01-01';
	var POS_EN_DATE = '2020-12-31';

	/** LANDSAT PRODUCTS (SELECT ONE *ACCORDING TO TIME PERIOD*) **/

	var IMG_L5 = 'LANDSAT/LT05/C02/T2_L2';  // FOR 2000 - 2012
	var IMG_L7 = 'LANDSAT/LE07/C01/T1_SR';  // FOR 2000 - 2012
	var IMG_L8 = 'LANDSAT/LC08/C01/T1_SR';  // FOR 2017 - Present

	// Function reused from Image indices and environmental data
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

	// CLOUD SCREENING FUNCTION
	var cloudMask = function(image) {
	  var qa = image.select('pixel_qa');
	  var cloud = qa.bitwiseAnd(1 << 5)
						.and(qa.bitwiseAnd(1 << 7))
						.or(qa.bitwiseAnd(1 << 3));
	  var mask2 = image.mask().reduce(ee.Reducer.min());
	  return image.updateMask(cloud.not()).updateMask(mask2);
	  };
	  

	// Ger Landsat images pre and post timeframe of consideration
	var PRE_IMG_LT = getLSAT(IMG_L7, REG_GH, PRE_ST_DATE, PRE_EN_DATE);
	print(PRE_IMG_LT);
	var POS_IMG_LT = getLSAT(IMG_L8, REG_GH, POS_ST_DATE, POS_EN_DATE);
	print(POS_IMG_LT);


	// FUNCTION FOR GETTING INDICES
	// NBR
	var getNBR = function(image) {
	var nir = image.select('nir');
	var sw1 = image.select('sw1');
	return nir.subtract(sw1).divide(nir.add(sw1)).rename('NBR');
	};
	// NDV
	var getNDV = function(image) {
	var nir = image.select('nir');
	var red = image.select('red');
	return nir.subtract(red).divide(nir.add(red)).rename('NDV');
	};

	// Get pre and post image indices, calculate median over all images
	var PRE_IMG_LT_NBR = PRE_IMG_LT.map(getNBR).median();
	var POS_IMG_LT_NBR = POS_IMG_LT.map(getNBR).median();
	var PRE_IMG_LT_NDV = PRE_IMG_LT.map(getNDV).median();
	var POS_IMG_LT_NDV = POS_IMG_LT.map(getNDV).median();

	// Subtract the post image from the pre image
	var DNBR = PRE_IMG_LT_NBR.subtract(POS_IMG_LT_NBR).rename('DNBR');
	var DNDV = PRE_IMG_LT_NDV.subtract(POS_IMG_LT_NDV).rename('DNDV');

	// Visualize
	print(DNDV);
	print(DNBR);
	var visParams = {bands: ['nir','grn','red'], min:0,max: 2000};

	// If image is not clear, use histogram to refine parameters
	Map.centerObject(REG_GH, 11);
	Map.addLayer(PRE_IMG_LT,visParams,'PRE');
	Map.addLayer(POS_IMG_LT,visParams,'POS');
	Map.addLayer(DNDV,{bands: ['DNDV'], min:-0.3,max: 0.5},'DNDV');
	Map.addLayer(DNBR,{bands: ['DNBR'], min:-0.2,max: 0.4},'DNBR');
	/**
	**/

	// HISTOGRAMS
	var histogram = ui.Chart.image.histogram({
	  image: DNDV.select('DNDV'),
	  region: REG_GH,
	  scale: 100,
	  minBucketWidth: 0.01 

	 });
	histogram.setOptions({
	  title: 'Histogram of DNDVI'
	});
	print(histogram);

	var histogram = ui.Chart.image.histogram({
	  image: DNBR.select('DNBR'),
	  region: REG_GH,
	  scale: 100,
	  minBucketWidth: 0.01 

	 });
	histogram.setOptions({
	  title: 'Histogram of DNBR'
	});
	print(histogram);

	// Inspect the histograms, use ground knowledge to set the masking threshold, apply mask, and clean up.
	var mskDNDV = DNDV.gt(0.08);
	var connections = mskDNDV.connectedPixelCount();    
	var deFORST = mskDNDV.updateMask(connections.gte(8));
	Map.addLayer(deFORST,{min:0,max:1},'maskDNDV');

	// How much changed? MODIS LANDCOVER
	var LCOVER = ee.ImageCollection('MODIS/006/MCD12Q1')
	  .filterDate(PRE_ST_DATE,PRE_EN_DATE)
	  .filterBounds(REG_GH)
	  .first()
	  .clip(REG_GH)
	  .select('LC_Type1');
	print(LCOVER);

	var mskLCOVER=LCOVER.updateMask(deFORST);

	// Add masked landcover map to Visualize
	var LCVis = {
	  min: 1.0,
	  max: 17.0,
	  palette: [
		'05450a', '086a10', '54a708', '78d203', '009900', 'c6b044', 'dcd159',
		'dade48', 'fbff13', 'b6ff05', '27ff87', 'c24f44', 'a5a5a5', 'ff6d4c',
		'69fff8', 'f9ffa4', '1c0dff'
	  ],
	};
	Map.addLayer(mskLCOVER, LCVis, 'Land Cover',0);

	// Add histogram to visualize which landcover types were converted.
	var histogram = ui.Chart.image.histogram({
	  image: mskLCOVER.select('LC_Type1'),
	  region: REG_GH,
	  scale: 500,
	  minBucketWidth: 1 

	 });
	histogram.setOptions({
	  title: 'Landcover change'
	});
	print(histogram);

## 06_Flood_Damage_Assessment ##


	// Note: Geometry around Tamale, extending to Nabengu
	// Based on news https://citinewsroom.com/2021/08/parts-of-tamale-sagnerigu-flooded-after-3-hour-downpour/

	// Adapted from UNI-SPIDER
	// https://www.un-spider.org/advisory-support/recommended-practices/recommended-practice-google-earth-engine-flood-mapping/step-by-step

	var before_start= '2021-06-01';
	var before_end  ='2021-07-30';

	// Now set the same parameters for AFTER the flood.
	var after_start='2021-08-01';
	var after_end  ='2021-08-30';

	/********************************************************************************************
							   SET SAR PARAMETERS (can be left default)*/

	var polarization = "VH"; /*or 'VV' --> VH mostly is the prefered polarization for flood mapping.
							   However, it always depends on your study area, you can select 'VV' 
							   as well.*/ 
	var pass_direction = "ASCENDING"; /* or 'ASCENDING'when images are being compared use only one 
							   pass direction. Consider changing this parameter, if your image 
							   collection is empty. In some areas more Ascending images exist than 
							   than descending or the other way around.*/
	var difference_threshold = 1.25; /*1.25; /*threshold to be applied on the difference image (after flood
							   - before flood). It has been chosen by trial and error. In case your
							   flood extent result shows many false-positive or negative signals, 
							   consider changing it! */

	//------------------------------- DATA SELECTION & PREPROCESSING --------------------------//

	// rename selected geometry feature 
	var aoi = ee.FeatureCollection(geometry);

	// Load and filter Sentinel-1 GRD data by predefined parameters 
	var collection= ee.ImageCollection('COPERNICUS/S1_GRD')                             // COPERNICUS Sentinel-1
	  .filter(ee.Filter.eq('instrumentMode','IW'))                                      // Mode Interferometric Wide
	  .filter(ee.Filter.listContains('transmitterReceiverPolarisation', polarization))  // Polarization
	  .filter(ee.Filter.eq('orbitProperties_pass',pass_direction))                      // Pass Ascending or Descending
	  .filter(ee.Filter.eq('resolution_meters',10))                                     // Resolution
	  .filterBounds(aoi)                                      // Filter by our bounds
	  .select(polarization);                                  // Select polarization
	  
	// Select images by predefined dates
	var before_collection = collection.filterDate(before_start, before_end);    // Get images before flood
	var after_collection = collection.filterDate(after_start,after_end);        // Get images after flood

	print(before_collection);
	print(after_collection);


	// Print selected tiles to the console

		  // Extract date from meta data
		  function dates(imgcol){
			var range = imgcol.reduceColumns(ee.Reducer.minMax(), ["system:time_start"]);
			var printed = ee.String('from ')
			  .cat(ee.Date(range.get('min')).format('YYYY-MM-dd'))
			  .cat(' to ')
			  .cat(ee.Date(range.get('max')).format('YYYY-MM-dd'));
			return printed;
		  }
		  // print dates of before images to console
		  var before_count = before_collection.size();
		  print(ee.String('Tiles selected: Before Flood ').cat('(').cat(before_count).cat(')'),
			dates(before_collection), before_collection);
		  
		  // print dates of after images to console
		  var after_count = before_collection.size();
		  print(ee.String('Tiles selected: After Flood ').cat('(').cat(after_count).cat(')'),
			dates(after_collection), after_collection);

	// Create a mosaic of selected tiles and clip to study area
	//var before = before_collection.mosaic().clip(aoi);
	//var after = after_collection.mosaic().clip(aoi);
	var before = before_collection.median().clip(aoi);
	var after = after_collection.median().clip(aoi);

	// Apply reduce the radar speckle by smoothing  
	var smoothing_radius = 50;
	var before_filtered = before.focal_mean(smoothing_radius, 'circle', 'meters');
	var after_filtered = after.focal_mean(smoothing_radius, 'circle', 'meters');


	//------------------------------- FLOOD EXTENT CALCULATION -------------------------------//

	// Calculate the difference between the before and after images
	//var difference = after_filtered.divide(before_filtered);
	var difference = after_filtered.subtract(before_filtered);

	// Apply the predefined difference-threshold and create the flood extent mask 
	var threshold = difference_threshold;
	var difference_binary = difference.lt(threshold);

		  // Include JRC layer on surface water seasonality to mask flood pixels from areas
		  // of "permanent" water (where there is water > 10 months of the year)
		  var swater = ee.Image('JRC/GSW1_0/GlobalSurfaceWater').select('seasonality');
		  var swater_mask = swater.gte(10).updateMask(swater.gte(10));
		  
		  //Flooded layer where perennial water bodies (water > 10 mo/yr) is assigned a 0 value
		  var flooded_mask = difference_binary.where(swater_mask,0);
		  // final flooded area without pixels in perennial waterbodies
		  var flooded = flooded_mask.updateMask(flooded_mask);
		  //var flooded = flooded_mask;
		  
		  // Compute connectivity of pixels to eliminate those connected to 8 or fewer neighbours
		  // This operation reduces noise of the flood extent product 
		  var connections = flooded.connectedPixelCount();    
		  var flooded = flooded.updateMask(connections.gte(8));
		  
		  // Mask out areas with more than 5 percent slope using a Digital Elevation Model 
		  var DEM = ee.Image('WWF/HydroSHEDS/03VFDEM');
		  var terrain = ee.Algorithms.Terrain(DEM);
		  var slope = terrain.select('slope');
		  var flooded = flooded.updateMask(slope.lt(5));

	// Calculate flood extent area
	// Create a raster layer containing the area information of each pixel 
	var flood_pixelarea = flooded.select(polarization)
	  .multiply(ee.Image.pixelArea());

	// Sum the areas of flooded pixels
	// default is set to 'bestEffort: true' in order to reduce compuation time, for a more 
	// accurate result set bestEffort to false and increase 'maxPixels'. 
	var flood_stats = flood_pixelarea.reduceRegion({
	  reducer: ee.Reducer.sum(),              
	  geometry: aoi,
	  scale: 10, // native resolution 
	  //maxPixels: 1e9,
	  bestEffort: true
	  });

	// Convert the flood extent to hectares (area calculations are originally given in meters)  
	var flood_area_ha = flood_stats
	  .getNumber(polarization)
	  .divide(10000)
	  .round(); 

	//------------------------------  DAMAGE ASSSESSMENT  ----------------------------------//

	//----------------------------- Exposed population density ----------------------------//

	// Load JRC Global Human Settlement Popluation Density layer
	// Resolution: 250. Number of people per cell is given.
	var population_count = ee.Image('JRC/GHSL/P2016/POP_GPW_GLOBE_V1/2015').clip(aoi);

	// Calculate the amount of exposed population
	// get GHSL projection
	var GHSLprojection = population_count.projection();

	// Reproject flood layer to GHSL scale
	var flooded_res1 = flooded
		.reproject({
		crs: GHSLprojection
	  });

	// Create a raster showing exposed population only using the resampled flood layer
	var population_exposed = population_count
	  .updateMask(flooded_res1)
	  .updateMask(population_count);

	//Sum pixel values of exposed population raster 
	var stats = population_exposed.reduceRegion({
	  reducer: ee.Reducer.sum(),
	  geometry: aoi,
	  scale: 250,
	  maxPixels:1e9 
	});

	// get number of exposed people as integer
	var number_pp_exposed = stats.getNumber('population_count').round();

	//----------------------------- Affected agricultural land ----------------------------//

	// using MODIS Land Cover Type Yearly Global 500m
	// filter image collection by the most up-to-date MODIS Land Cover product 
	var YEAR = ee.Date.parse('YYYY-MM-dd',after_end).get('year').subtract(1);
	var LCst = ee.Date.fromYMD(YEAR, 1, 1);
	var LCen = ee.Date.fromYMD(YEAR,12,30);

	var LC = ee.ImageCollection("MODIS/006/MCD12Q1")
	  .filterBounds(aoi)
	  .filterDate(LCst,LCen)
	  .select("LC_Type1")
	  .first()
	  .clip(aoi);

	print(LC);

	// Extract only cropland pixels using the classes cropland (>60%) and Cropland/Natural 
	// Vegetation Mosaics: mosaics of small-scale cultivation 40-60% incl. natural vegetation
	var cropmask = LC.eq(12).or(LC.eq(14));
	var cropland = LC.updateMask(cropmask);
	  
	// get MODIS projection
	var MODISprojection = LC.projection();

	// Reproject flood layer to MODIS scale
	var flooded_res = flooded
		.reproject({
		crs: MODISprojection
	  });

	// Calculate affected cropland using the resampled flood layer
	var cropland_affected = flooded_res
	  .updateMask(cropland)

	// get pixel area of affected cropland layer
	var crop_pixelarea = cropland_affected
	  .multiply(ee.Image.pixelArea()); //calcuate the area of each pixel 

	// sum pixels of affected cropland layer
	var crop_stats = crop_pixelarea.reduceRegion({
	  reducer: ee.Reducer.sum(), //sum all pixels with area information                
	  geometry: aoi,
	  scale: 500,
	  maxPixels: 1e9
	  });
	  
	// convert area to hectares
	var crop_area_ha = crop_stats
	  .getNumber(polarization)
	  .divide(10000)
	  .round();

	//-------------------------------- Affected urban area ------------------------------//

	// Using the same MODIS Land Cover Product 
	// Filter urban areas
	var urbanmask = LC.eq(13)
	var urban = LC
	  .updateMask(urbanmask)

	//Calculate affected urban areas using the resampled flood layer
	var urban_affected = urban
	  .mask(flooded_res)
	  .updateMask(urban);

	// get pixel area of affected urban layer
	var urban_pixelarea = urban_affected
	  .multiply(ee.Image.pixelArea()); //calcuate the area of each pixel 

	// sum pixels of affected cropland layer
	var urban_stats = urban_pixelarea.reduceRegion({
	  reducer: ee.Reducer.sum(), //sum all pixels with area information                
	  geometry: aoi,
	  scale: 500,
	  bestEffort: true,
	  });

	// convert area to hectares
	var urban_area_ha = urban_stats
	  .getNumber('LC_Type1')
	  .divide(10000)
	  .round();

	//------------------------------  DISPLAY PRODUCTS  ----------------------------------//

	// Before and after flood SAR mosaic
	Map.centerObject(aoi,8);
	Map.addLayer(before_filtered, {min:-25,max:0}, 'Before Flood',0);
	Map.addLayer(after_filtered, {min:-25,max:0}, 'After Flood',1);

	// Difference layer
	Map.addLayer(difference,{min:0,max:2},"Difference Layer",0);

	// Flooded areas
	Map.addLayer(flooded,{palette:"0000FF"},'Flooded areas');

	// Population Density
	var populationCountVis = {
	  min: 0,
	  max: 200.0,
	  palette: ['060606','337663','337663','ffffff'],
	};
	Map.addLayer(population_count, populationCountVis, 'Population Density',0);

	// Exposed Population
	var populationExposedVis = {
	  min: 0,
	  max: 200.0,
	  palette: ['yellow', 'orange', 'red'],
	};
	Map.addLayer(population_exposed, populationExposedVis, 'Exposed Population');

	// MODIS Land Cover
	var LCVis = {
	  min: 1.0,
	  max: 17.0,
	  palette: [
		'05450a', '086a10', '54a708', '78d203', '009900', 'c6b044', 'dcd159',
		'dade48', 'fbff13', 'b6ff05', '27ff87', 'c24f44', 'a5a5a5', 'ff6d4c',
		'69fff8', 'f9ffa4', '1c0dff'
	  ],
	};
	Map.addLayer(LC, LCVis, 'Land Cover',0);

	// Cropland
	var croplandVis = {
	  min: 0,
	  max: 14.0,
	  palette: ['30b21c'],
	};
	Map.addLayer(cropland, croplandVis, 'Cropland',0);

	// Affected cropland
	Map.addLayer(cropland_affected, croplandVis, 'Affected Cropland'); 

	// Urban
	var urbanVis = {
	  min: 0,
	  max: 13.0,
	  palette: ['grey'],
	};
	Map.addLayer(urban, urbanVis, 'Urban',0);

	// Affected urban
	Map.addLayer(urban_affected, urbanVis, 'Affected Urban'); 


	//------------------------------------- EXPORTS ------------------------------------//
	// Export flooded area as TIFF file 
	Export.image.toDrive({
	  image: flooded, 
	  description: 'Flood_extent_raster',
	  fileNamePrefix: 'flooded',
	  region: aoi, 
	  maxPixels: 1e10
	});

	// Export flooded area as shapefile (for further analysis in e.g. QGIS)
	// Convert flood raster to polygons
	var flooded_vec = flooded.reduceToVectors({
	  scale: 10,
	  geometryType:'polygon',
	  geometry: aoi,
	  eightConnected: false,
	  bestEffort:true,
	  tileScale:2,
	});

	// Export flood polygons as shape-file
	Export.table.toDrive({
	  collection:flooded_vec,
	  description:'Flood_extent_vector',
	  fileFormat:'SHP',
	  fileNamePrefix:'flooded_vec'
	});

	// Export auxcillary data as shp?
	// Exposed population density
	Export.image.toDrive({
	  image:population_exposed,
	  description:'Exposed_Populuation',
	  scale: 250,
	  fileNamePrefix:'population_exposed',
	  region: aoi,
	  maxPixels:1e10
	});

	//---------------------------------- MAP PRODUCTION --------------------------------//

	//-------------------------- Display the results on the map -----------------------//

	// set position of panel where the results will be displayed 
	var results = ui.Panel({
	  style: {
		position: 'bottom-left',
		padding: '8px 15px',
		width: '350px'
	  }
	});

	//Prepare the visualtization parameters of the labels 
	var textVis = {
	  'margin':'0px 8px 2px 0px',
	  'fontWeight':'bold'
	  };
	var numberVIS = {
	  'margin':'0px 0px 15px 0px', 
	  'color':'bf0f19',
	  'fontWeight':'bold'
	  };
	var subTextVis = {
	  'margin':'0px 0px 2px 0px',
	  'fontSize':'12px',
	  'color':'grey'
	  };

	var titleTextVis = {
	  'margin':'0px 0px 15px 0px',
	  'fontSize': '18px', 
	  'font-weight':'', 
	  'color': '3333ff'
	  };

	// Create lables of the results 
	// Titel and time period
	var title = ui.Label('Results', titleTextVis);
	var text1 = ui.Label('Flood status between:',textVis);
	var number1 = ui.Label(after_start.concat(" and ",after_end),numberVIS);

	// Alternatively, print dates of the selected tiles
	//var number1 = ui.Label('Please wait...',numberVIS); 
	//(after_collection).evaluate(function(val){number1.setValue(val)}),numberVIS;

	// Estimated flood extent 
	var text2 = ui.Label('Estimated flood extent:',textVis);
	var text2_2 = ui.Label('Please wait...',subTextVis);
	dates(after_collection).evaluate(function(val){text2_2.setValue('based on Senintel-1 imagery '+val)});
	var number2 = ui.Label('Please wait...',numberVIS); 
	flood_area_ha.evaluate(function(val){number2.setValue(val+' hectares')}),numberVIS;

	// Estimated number of exposed people
	var text3 = ui.Label('Estimated number of exposed people: ',textVis);
	var text3_2 = ui.Label('based on GHSL 2015 (250m)',subTextVis);
	var number3 = ui.Label('Please wait...',numberVIS);
	number_pp_exposed.evaluate(function(val){number3.setValue(val)}),numberVIS;

	// Estimated area of affected cropland 
	var MODIS_date = ee.String(LC.get('system:index')).slice(0,4);
	var text4 = ui.Label('Estimated affected cropland:',textVis);
	var text4_2 = ui.Label('Please wait', subTextVis)
	MODIS_date.evaluate(function(val){text4_2.setValue('based on MODIS Land Cover '+val +' (500m)')}), subTextVis;
	var number4 = ui.Label('Please wait...',numberVIS);
	crop_area_ha.evaluate(function(val){number4.setValue(val+' hectares')}),numberVIS;

	// Estimated area of affected urban
	var text5 = ui.Label('Estimated affected urban areas:',textVis);
	var text5_2 = ui.Label('Please wait', subTextVis)
	MODIS_date.evaluate(function(val){text5_2.setValue('based on MODIS Land Cover '+val +' (500m)')}), subTextVis;
	var number5 = ui.Label('Please wait...',numberVIS);
	urban_area_ha.evaluate(function(val){number5.setValue(val+' hectares')}),numberVIS;

	// Disclaimer
	var text6 = ui.Label('Disclaimer: This product has been derived automatically without validation data. All geographic information has limitations due to the scale, resolution, date and interpretation of the original source materials. No liability concerning the content or the use thereof is assumed by the producer.',subTextVis)

	// Produced by...
	var text7 = ui.Label('Script produced by: UN-SPIDER December 2019', subTextVis)

	// Add the labels to the panel 
	results.add(ui.Panel([
			title,
			text1,
			number1,
			text2,
			text2_2,
			number2,
			text3,
			text3_2,
			number3,
			text4,
			text4_2,
			number4,
			text5,
			text5_2,
			number5,
			text6,
			text7]
		  ));

	// Add the panel to the map 
	Map.add(results);

	//----------------------------- Display legend on the map --------------------------//

	// Create legend (*credits to thisearthsite on Open Geo Blog: https://mygeoblog.com/2016/12/09/add-a-legend-to-to-your-gee-map/)
	// set position of panel
	var legend = ui.Panel({
	  style: {
		position: 'bottom-right',
		padding: '8px 15px',
	  }
	});
	 
	// Create legend title
	var legendTitle = ui.Label('Legend',titleTextVis);
	 
	// Add the title to the panel
	legend.add(legendTitle);
	 
	// Creates and styles 1 row of the legend.
	var makeRow = function(color, name) {
	 
		  // Create the label that is actually the colored box.
		  var colorBox = ui.Label({
			style: {
			  backgroundColor: color,
			  // Use padding to give the box height and width.
			  padding: '8px',
			  margin: '0 0 4px 0'
			}
		  });
	 
		  // Create the label filled with the description text.
		  var description = ui.Label({
			value: name,
			style: {margin: '0 0 4px 6px'}
		  });
	 
		  // return the panel
		  return ui.Panel({
			widgets: [colorBox, description],
			layout: ui.Panel.Layout.Flow('horizontal')
		  });
	};
	 
	//  Palette with the colors
	var palette =['#0000FF', '#30b21c', 'grey'];
	 
	// name of the legend
	var names = ['potentially flooded areas','affected cropland','affected urban'];
	 
	// Add color and and names
	for (var i = 0; i < 3; i++) {
	  legend.add(makeRow(palette[i], names[i]));
	  }  

	// Create second legend title to display exposed population density
	var legendTitle2 = ui.Label({
	value: 'Exposed population density',
	style: {
	fontWeight: 'bold',
	fontSize: '15px',
	margin: '10px 0 0 0',
	padding: '0'
	}
	});

	// Add second title to the panel
	legend.add(legendTitle2);

	// create the legend image
	var lon = ee.Image.pixelLonLat().select('latitude');
	var gradient = lon.multiply((populationExposedVis.max-populationExposedVis.min)/100.0).add(populationExposedVis.min);
	var legendImage = gradient.visualize(populationExposedVis);
	 
	// create text on top of legend
	var panel = ui.Panel({
	widgets: [
	ui.Label('> '.concat(populationExposedVis['max']))
	],
	});
	 
	legend.add(panel);
	 
	// create thumbnail from the image
	var thumbnail = ui.Thumbnail({
	image: legendImage,
	params: {bbox:'0,0,10,100', dimensions:'10x50'},
	style: {padding: '1px', position: 'bottom-center'}
	});
	 
	// add the thumbnail to the legend
	legend.add(thumbnail);
	 
	// create text on top of legend
	var panel = ui.Panel({
	widgets: [
	ui.Label(populationExposedVis['min'])
	],
	});
	 
	legend.add(panel);
	 
	// add legend to map (alternatively you can also print the legend to the console)
	Map.add(legend);    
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

