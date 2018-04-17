The `api_sample.py` demonstrates the ability to call a method or module, which will be querying the data from your own programs/scripts/products by importing the appropriate libraries.

### Unified JSON response structure
The Python 3.x API returns data and error formatted using JSON with the respect, whenever it is possible, of the following structure:
#### Data response 

        "source": [
          {
            "id": "identifier of the source",
            "parameters": {
              "class": "type or family of the identifier",
              "title": "title of the source,
              "file": "source file related to the identifier",
              "url": "link to source"
            }

#### Error response 

    {
      "object": "The impacted object",
      "status": "The whole captured error",
      "success": "status of the error such as false or true"
    }

### Vulnerability information
#### Available methods 
* `get_info()`: Retrieve basic vulnerability identifier and parameters (summary, published and modified dates)
* `get_references()`: Retrieve references (vendors and url)
* `get_all()`: Invoke both` get_info()` and `get_references()`

#### API snippet 
    from core.Information import Information

    cve = "CVE-2017-5715"
    info = Information(cve).get_info()
    refs = Information(cve).get_references()
    basic_data = Information(cve).get_all()

    print(info)
    print(refs)
    print(basic_data)

### Vulnerability classification
* `get_targets()`: Retrieve data related to the affected platforms and packages.
* `get_weaknesses()`: Return information with all weaknesses and identifiers aligned with Mitre standards and other efforts (OWASP, WASC, etc ...)
* `get_all()`: Invoke both` get_targets()` and `get_weaknesses()`

#### API snippet 
    from core.Classification import Classification

    cve = "CVE-2017-0199"
    targets = Classification(cve).get_targets()
    weaknesses = Classification(cve).get_weaknesses()
    classification_data = Classification(cve).get_all()

    print(targets)
    print(weaknesses)
    print(classification_data)

### Vulnerability risk
* `get_cvss2()`: Returns CVSS 2 vectors and scores
* `get_cvss3()`: Returns CVSS 3 vectors and scores
* `get_cvss()`: Invoke both` get_cvss2()` and `get_cvss3()`

#### API snippet 
    from core.Risk import Risk

    cve = "CVE-2017-0199"
    cvss2 = Risk(cve).get_cvss2()
    cvss3 = Risk(cve).get_cvss3()
    cvss = Classification(cve).get_cvss()

    print(cvss2)
    print(cvss3)
    print(cvss)
