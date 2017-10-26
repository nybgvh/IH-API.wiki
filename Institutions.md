Returns a list of institutions.

## Resource URL

/v1/institutions/search

## Parameters


Name | Data Type | Required/Optional | Description
--- | --- | --- | ---
city | string | optional | Search institutions by city (e.g. "milwakee")
state | string | optional | Search institutions by state (e.g. "new york")
country | string | optional | Search institutions by country (e.g. "india")
organization | string | optional | Search institutions by name (e.g. "new york state museum")
code | string | optional |  Search institutions by code (e.g. "ala")
sort | string | optional |  Sort results (values: "organization", "code", "city", "state", "country", "specimenTotal")
limit | number | optional |  Specify the number of records to return (e.g. 50)
dateModified | string | optional |  Date of the last modification of the record. (MM/DD/YYYY Format, operators: <, >) (e.g. ">10/6/2015")
download| string | optional |  Download as CSV File (value: "yes")

## Sample Request
### GET

http://sweetgum.nybg.org/science/api/v1/institutions/search?code=ala

http://sweetgum.nybg.org/science/api/v1/institutions/search?country=u.s.a.&state=new%20york

http://sweetgum.nybg.org/science/api/v1/institutions/search?state=new%20york&limit=10&sort=specimenTotal 

http://sweetgum.nybg.org/science/api/v1/institutions/search?dateModified=>1/30/2015&country=india

http://sweetgum.nybg.org/science/api/v1/institutions/search?state=california&download=yes

## Sample Response
    
        {
                "meta": {
                      "hits": 1,
                      "code": 200
                },
                "data": [
                   {
                      "irn": 124322,
                      "organization": "University of Alaska Museum of the North",
					  "code": "ALA",
					  "division": "",
					  "department": "",
					  "specimenTotal": 200000,
					  "address": {
							"physicalStreet": "",
							"physicalCity": "Fairbanks",
							"physicalState": "Alaska",
							"physicalZipCode": "",
							"physicalCountry": "U.S.A.",
							"postalStreet": "P.O. Box 756960, 1962 Yukon Drive",
							"postalCity": "Fairbanks",
							"postalState": "Alaska",
							"postalZipCode": "",
							"postalCountry": "U.S.A."
						},
						"contact": {
							"phone": "[1] 907 474 7109",
							"email": "smickertbond@alaska.edu",
							"webUrl": "http://www.uaf.edu/museum/collections/herb/"
						},
						"location": {
							"lat": 64.858009,
							"lon": -147.838211
						},
						"dateModified": "2017-09-13"
                   }      
                ]
        }

## Response Values
Name | Data Type | Description
--- | --- | --- 
irn | number | Unique institution identifier for IH record (e.g. http://sweetgum.nybg.org/science/ih/herbarium_details.php?irn=127029)
organization | string | Name of this institution
code | string | Unique code for this institution 
division | string | Division for this institution
department | string | Department for this institution
specimenTotal | string | Total specimens for this institution
address | dict | Address data for this institution
address.physicalStreet | string | Physical street address for this institution
address.physicalCity | string | Physical city for this institution
address.physicalState | string | Physical state for this institution 
address.physicalZipCode | string | Physical zip code for this institution 
address.physicalCountry | string | Physical country for this institution
address.postalStreet | string | Postal street address for this institution
address.postalCity | string | Postal city for this institution
address.postalState | string | Postal state for this institution 
address.postalZipCode | string | Postal zip code for this institution 
address.postalCountry | string | Postal country for this institution
contact | dict | Contact data for this institution
contact.phone | string | Phone number for this institution
contact.email | string | Email for this institution 
contact.webUrl | string | URL for this institution page 
location | dict | Location data for this institution
location.lat | double | Latitude position
location.lon | double | Longitude position
dateModified | string | Date of the last modification of the record 

## Javascript

Make a Javascript AJAX request:

    $.ajax({
            url: 'http://sweetgum.nybg.org/science/api/v1/institutions/search',
            dataType: 'json',
            type: 'GET',
			data: {dateModified: ">1/30/2015", country:"india"},
            success: function(res){
			   $.each(res.data, function(index, element){
				   $('#herbarium').append(element.organization + '<br>');
			   });
            }
          });


 
## PHP 

Using the API with PHP:

      $url = "http://sweetgum.nybg.org/science/api/v1/institutions/search?country=india";
 
      $curl = curl_init();
      curl_setopt_array($curl, array(
         CURLOPT_RETURNTRANSFER => 1,
         CURLOPT_URL => $url
      ));

      $response = curl_exec($curl);
      curl_close($curl);
      $json = json_decode($response);

      foreach( $json->data as $org )
      {
         echo $org->organization . '<br>';
      }


