You can send **multipart/form-data** request too using this library. A sample MultipartRequest will look like:

    val imageFile = File(Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_PICTURES), "bird.jpg")
    val request = MultipartRequest(MultipartRequest.POST, Urls.ADD_PROSPECT_ASSET.url, MyMultipartResponse.class,
                myApiCallback)

        request.addTextData("Email", "rastogi.tech@gmail.com") //Sending text with multipart request
        request.addTextData("Name", "Rahul Rastogi")
        request.addFileData("ImageAssetFile", "", imageFile) //sending image file corresponding to a key

        request.execute()