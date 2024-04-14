##  Infrastructure: [MapBox](https://docs.mapbox.com/mapbox-tiling-service/guides/)

### Pros:
- Handles storage of data.
- Seamless upload process.
- Contains an API that handles uploading, serving, and retrieving tiles. 

### Cons:
- Scalability might be limited due to cost. 

### Pricing: 

For reference, the [rgb image of Old Valley Trail ](https://studio.mapbox.com/tilesets/joedunckodevyoungstown.7wrx6scz) has an area of 0.312861 square kilometers. Also, from my findings, it seems like the images provided by India are all processed and stored with a max zoom greater than 17. 

`The line item you see on your invoice depends on the tileset's `maxzoom` value, which is determined automatically by the Uploads API.`
- This meaning we do not get to choose at what zoom level that the Uploads API processes and stores the Raster Tiles for the drone images. 

#### Processing
- Tileset Processing with a max zoom between 7 to 11 - Free up to 1.5 billion square kilometers per month.
	- This means that you can process ~4 billion images similar to the referenced image above per month for free. 
	- After surpassing the limit of the monthly free tier, these are the following prices:
		cost per 1,000 square kilometers per month:
		- 1.5B - 15B: $0.0004
		- 15B - 150B: $0.00032
		- 150B+: $0.00024
	
- Tileset Processing with a max zoom between 12 to 14 - Free up to 1 million square kilometers per month.
	- This means that you can process ~3 million images similar to the referenced image above per month for free. 
	-  After surpassing the limit of the monthly free tier, these are the following prices:
		cost per 1,000 square kilometers per month:
		- 1M - 10M: $0.008
		- 10M - 100M: $0.0064
		- 100M+: $0.0048
		
- Tileset Processing with a max zoom between 15 and 17 - Free up to 20,000 square kilometers per month.
	- This means that you can process ~63,000 images similar to the referenced image above per month for free. 
	- After surpassing the limit of the monthly free tier, these are the following prices:
		cost per 1,000 square kilometers per month:
		- 20,001 - 200,000: $0.25
		- 200,001 - 2,000,000: $0.20
		- 2,000,001+: $0.15
	
- Tileset Processing with a max zoom greater than 17 - Free up to 350 square kilometers per month.
	- This means that you can process ~1000 images similar to the referenced image above per month for free. 

#### Hosting

Hosting pricing works like this. the total area of all hosted Tilesets (square kilometers) gets multiplied for the current day in the billing period. For instance, If you're hosting 1 million square kilometers of Tilesets in MapBox, the first day of hosting the 1 million square kilometers of Tilesets counts as a total storage of 1 Million square kilometers. The second day counts as a total storage of 2 Million square kilometers, and so on up until the last day of the billing period. 

- Storing Tilesets with a max zoom between 7 to 11 - Free up to 45 Billion square kilometers.
	- This means that you can store ~4 billion images similar to the referenced image above for free.
- Storing tilesets with a max zoom between 12 to 14 - Free up to 30 Million square kilometers.
	- This means that you can store ~3 million images similar to the referenced image above for free.
- Storing Tilesets with a max zoom between 15 to 17 - Free up to 600,000 square kilometers.
	- This means that you can store ~60,000 images similar to the referenced image above for free.
- Storing Tilesets with a max zoom greater than 17 - Free up to 10,500 square kilometers. 
	- This means that you can store ~1,000 images similar to the referenced image above for free.

#### Tileset Requests
- 750,000 Monthly free tile requests 
	- 750,001 to 2,000,000: $0.25 per 1,000 requests. 
	- 2,000,001 to 4,000,000: $0.20 per 1,000 requests.
	- 4,000,001+: $0.15 per 1,000 requests.

### Stored Data

### Location 
```
{
   id: 1,
   organization_id: 1,
   name: "Lorem Ipsum",
   description: "Lorem Ipsum",
   center_coordinate: [-80.678403(lng),41.096736(lat)],
   created_at: "2024-01-30 15:29:17.298516"
}
```

#### Image
```
{
   id: 1,
   location_id: 1 (FK),
   upload_id: "hij456", // Used to track progress when image is first uploaded.
   type: RGB(ENUM),
   file_name: "file name",
   created_at: "2024-01-30 15:29:17.298516"
   tileset_id: "joedunckodevyoungstown.unique-tileset-id", // Ref to id of tileset hosted in mapbox.
}
```

### Image Upload process

In the UI, we could have an upload page for a certain location with an image dropbox and an image type selector. There is not really a way that I know of to know what the image type is. I'm thinking some spectral analysis could tell us what type of image the .tiff is but I haven't had much time to look at that. I ran sample .tiff images through [GDAL](https://gdal.org/index.html) to grab the metadata, but there was nothing in the metadata that points towards differentiating image types. 

#### Retrieve S3 credentials (provided by MapBox)

```Request
POST https://api.mapbox.com/uploads/v1/joedunckodevyoungstown/credentials
```

```Response
{  
   "accessKeyId": "{accessKeyId}",
   "bucket": "{bucket}",
   "key": "{key}",
   "secretAccessKey": "{secretAccessKey}",
   "sessionToken": "{sessionToken}",
   "url": "{url}"
}
```

#### Staging Image for Upload

An image is required to be "staged" in S3 in order to be uploaded using the Uploads API. The process will look similar to this.

```
import boto3

# Create an S3 client
s3_client = boto3.client('s3', region_name='us-east-1')

bucket_name = 'bucket_name'
key = 'key'

@router.post("/stage")
def stage_image(obj_in: schemas.StageImage)

   # Upload the file to S3
   response = s3_client.upload_file(obj_in.file_name, bucket_name, key)

   return response
```

#### Uploading Image

```Request
POST

https://api.mapbox.com/uploads/v1/joedunckodevyoungstown

{
   tileset: "joedunckodevyoungstown.unique-tileset-id",
   url: "S3/url/of/staged/image",
   name: "name-of-tileset" (Optional, limited to 64 Chars),
}
```

```Response
{  
   "complete": false,
   "tileset": "joedunckodevyoungstown.unique-tileset-id",
   "error": null,
   "id": "hij456",
   "name": "example-markers",
   "modified": "{timestamp}",
   "created": "{timestamp}",
   "owner": "joedunckodevyoungstown",
   "progress": 0 (0 means started, 1 means uploaded)
}
```

#### Retrieving Upload Status

```Request
GET https://api.mapbox.com/uploads/v1/joedunckodevyoungstown/hij456
```

```Response
{  
   "complete": true,
   "tileset": "joedunckodevyoungstown.unique-tileset-id",
   "error": null,
   "id": "hij456",
   "name": "example-markers",
   "modified": "{timestamp}",
   "created": "{timestamp}",
   "owner": "joedunckodevyoungstown",
   "progress": 1  (0 means started, 1 means uploaded)
}
```

#### Retrieve Raster Tile's from MapBox
```Request
GET https://api.mapbox.com/v4/{tileset_id}/{zoom}/{x}/{y}{@2x}.{format}
```

The raster tiles can be rendered using MapBox's Tile Layer in React. 

### How do we display the drone image on a map?
>**Note**: I have used `Collection` and `Location` interchangeably as I previously have been undecided about which is better for our application. 

My way of thinking is that we retrieve the `Location`. We can then retrieve the latest images of each Type (NIR, Red Edge, RGB, DTM). In practice, the way I only retrieve the latest images of each type is using the following query:

![Screenshot 2024-04-09 at 2 25 42 PM](https://github.com/dev-youngstown/wiki/assets/76223327/bb6e74f0-5dfe-4133-ad80-a1a1ebddd8fd)

Displaying Image on the map at a certain Location

![Screenshot 2024-04-09 at 2 28 47 PM](https://github.com/dev-youngstown/wiki/assets/76223327/c0cd49b4-d4a3-4bff-b5d1-3500d1fa2e98)

![Screenshot 2024-04-12 at 7 26 20 PM](https://github.com/dev-youngstown/wiki/assets/76223327/ba3b5ba5-d085-4148-8e07-fe7383571360)

#### Handling displaying different layers of Location

![Screenshot 2024-04-09 at 2 33 04 PM](https://github.com/dev-youngstown/wiki/assets/76223327/3d0ee71c-3528-4568-99ce-aeb1e7c6e182)

<img width="236" alt="Screenshot 2024-04-12 at 7 27 32 PM" src="https://github.com/dev-youngstown/wiki/assets/76223327/e7fc5444-cb7b-48b2-b52f-dc90ef2fb4f6">

![Screenshot 2024-04-12 at 7 27 58 PM](https://github.com/dev-youngstown/wiki/assets/76223327/d508acbf-c367-4810-b823-c1de1894a1d8)

#### Handling displaying the history of images

![Screenshot 2024-04-09 at 2 31 53 PM](https://github.com/dev-youngstown/wiki/assets/76223327/0abe6c92-877c-4311-bcb0-4daf269a9095)
![Screenshot 2024-04-09 at 2 34 55 PM](https://github.com/dev-youngstown/wiki/assets/76223327/1d1aa20e-7ffb-4919-b34c-1f98d96a353a)
![Screenshot 2024-04-12 at 7 28 48 PM](https://github.com/dev-youngstown/wiki/assets/76223327/996e03d7-2520-462b-abd7-52e00d30a4ba)


