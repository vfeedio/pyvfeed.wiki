The `api_sample.py` demonstrates the ability to call a method or module, which will be querying the data from your own programs/scripts/products by importing the appropriate libraries.

### Unified JSON data response
The Python 3.x API returns data formatted using JSON with the respect, whenever it is possible, of the following structure:

        "source": [
          {
            "id": "identifier of the source",
            "parameters": {
              "class": "type or family of the identifier",
              "title": "title of the source,
              "file": "source file related to the identifier",
              "url": "link to source"
            }

### Unified JSON error response
Whenever an error occurs, it will respect the following structure:

    {
      "object": "The impacted object",
      "status": "The whole captured error",
      "success": "status of the error such as false or true"
    }

