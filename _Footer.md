Create your own plan for STEP1!
``<input type="file" id="file-input">
<button onclick="uploadFile()">Upload File</button>``

``
function uploadFile() {
  // Get the file input element and the selected file
  const fileInput = document.getElementById('file-input');
  const file = fileInput.files[0];

  // Create a new FormData object and add the file to it
  const formData = new FormData();
  formData.append('file', file);

  // Send a POST request to the server with the file data
  fetch('/upload', {
    method: 'POST',
    body: formData
  })
  .then(response => {
    // Handle the response from the server
    console.log('File uploaded successfully!');
  })
  .catch(error => {
    // Handle any errors that occur during the upload process
    console.error('An error occurred while uploading the file:', error);
  });
}

``