### Usage
The Python 3 API is extremely easy to use and can be integrated within any Unix environment (_with pre-requisites_). To start using the API in CLI mode, just type the following:

    ./pyvfeed.py 
    usage: pyvfeed.py [-h] [--version] [--update] [--information CVE, CPE]
                      [--classification CVE, CPE] [--risk CVE, CPE]
                      [--inspection CVE, CPE] [--exploitation CVE, CPE]
                      [--defense CVE, CPE] [--export CVE, CPE]

    optional arguments:
      -h, --help            show this help message and exit
      --version             API info
      --update              Database update
      --information CVE, CPE
                        Get information data
      --classification CVE, CPE
                        Get classification data
      --risk CVE, CPE       Get risk data
      --inspection CVE, CPE
                        Get Vulnerability testing data
      --exploitation CVE, CPE
                        Get exploits and PoCs data
      --defense CVE, CPE    Get detective, reactive & preventive data
      --export CVE, CPE     Export all metadata to JSON or YAML file

The simple `help` will indicate how to use the CLI.

**For confidentiality reasons, we will not publish full JSON extracts with all our sources. Only sample JSON extract will be displayed. **

### Getting information

The basic vulnerability information extraction can be achieved using the `--information` method.

Example:

     ./pyvfeed.py --info CVE-2017-9805

The result is a JSON output.

    {
      "information": {
        "description": [
      {
        "id": "CVE-2017-9805",
        "published": "2018-04-12T07:01Z",
        "modified": "2018-04-12T07:01Z",
        "summary": "The REST Plugin in Apache Struts 2.1.2 through 2.3.x before 2.3.34 and 2.5.x before 2.5.13 uses an XStreamHandler with an instance of XStream for deserialization without any type filtering, which can lead to Remote Code Execution when deserializing XML payloads."
      }
    ],
    "references": [
      {
        "vendor": "MISC",
        "url": "http://www.oracle.com/technetwork/security-advisory/alert-cve-2017-9805-3889403.html"
      },
      {
        "vendor": "MISC",
        "url": "http://www.securityfocus.com/bid/100609"
      },
      {
        "vendor": "MISC",
        "url": "http://www.securitytracker.com/id/1039263"
      },
      {
        "vendor": "MISC",
        "url": "https://blogs.apache.org/foundation/entry/apache-struts-statement-on-equifax"
      },
     ( ------ SAMPLE DATA ONLY ---------- )

### Getting classification

Targets and weaknesses can be retrieved using `--classification` method:

./pyvfeed.py --classification CVE-2017-9805
{
  "classification": {
    "targets": [
      {
        "title": "Apache Software Foundation Struts 2.1.2",
        "cpe2.2": "cpe:/a:apache:struts:2.1.2",
        "cpe2.3": "cpe:2.3:a:apache:struts:2.1.2:*:*:*:*:*:*:*"
      },
      {
        "title": "Apache Software Foundation Struts 2.1.3",
        "cpe2.2": "cpe:/a:apache:struts:2.1.3",
        "cpe2.3": "cpe:2.3:a:apache:struts:2.1.3:*:*:*:*:*:*:*"
      },
      {
        "title": "Apache Software Foundation Struts 2.1.4",
        "cpe2.2": "cpe:/a:apache:struts:2.1.4",
        "cpe2.3": "cpe:2.3:a:apache:struts:2.1.4:*:*:*:*:*:*:*"

    ],
    "weaknesses": [
      {
        "id": "CWE-502",
        "parameters": {
          "class": "weakness",
          "title": "Deserialization of Untrusted Data",
          "relationship": "CWE-915,CWE-913",
          "url": "https://cwe.mitre.org/data/definitions/502.html",
          "attack_patterns": null,
          "ranking": {
            "category": [
              {
                "Validate Inputs": {
                  "parameters": {
                    "id": "CWE-1019",
                    "url": "https://cwe.mitre.org/data/definitions/1019.html"
                  }
                }
              },
              {
                "CERT Java Secure Coding Section 13 - Serialization (SER)": {
                  "parameters": {
                    "id": "CWE-858",
                    "url": "https://cwe.mitre.org/data/definitions/858.html"
                  }
                }
              },
              {
                "SFP Secondary Cluster: Tainted Input to Variable": {
                  "parameters": {
                    "id": "CWE-994",
                    "url": "https://cwe.mitre.org/data/definitions/994.html"
                  }
                }
              }
            ],
            "wasc": null
          }
        }
      }
    ]
  }
}
