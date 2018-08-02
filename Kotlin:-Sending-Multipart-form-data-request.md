You can send **multipart/form-data** request too using this library. A sample MultipartRequest will look like:
    
    //Get a File to be uploaded on server
    val imageFile = File(Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_PICTURES), "user.jpg")
    
    //Preparing MultipartRequest to upload a file on server with some data
    val request = MultipartRequest(MultipartRequest.POST, Urls.PROFILE_UPDATE_URL, ProfileUpdateResponse::class.java,
                myApiCallback)

        request.addTextData("Email", "rastogi.tech@gmail.com") //Sending text with multipart request
        request.addTextData("Name", "Rahul Rastogi")
        request.addFileData("ImageAssetFile", "", imageFile) //sending image file corresponding to a key

        request.execute()