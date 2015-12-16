#API Document#

###Get a list of items according to client’s requirement###
Method: **Get**needToken: **Yes**
Request
> api/wishItem/?listType={“outstanding” / “history” / “all”}
Response|
 |{
  “wishItems”:
  [
    {
      “name” : “crisps”,
      “quantity” : 2, //
      “hasBrought” : true / false, //
      “buyRepetition” : 10
      noOfLikes:
	  liked:
      snackImageUrl
      price
      requesterName //
      availableLocations
	 _id // wish item id
	 itemId // thing id
    },
    {
      “name” : “gummy bear”,
      “quantity” : 2,
      “hasBrought” : true / false,
      “BuyRepetition” : 10
      noOfLikes:
      liked:
      snackImageUrl
      price
      requester
      availableLocaltions
	  _id // wish item id
	  itemId // thing id
    }
  ]
}

