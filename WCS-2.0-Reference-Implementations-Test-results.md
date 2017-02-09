Date | Server | What was tested | Version of the test | Result notes | Link to image
--- | --- | --- | ---  | --- | --- |
09-02-2017 |[OSGeo MapServer](http://ows.eox.at/cite/mapserver?service=wcs&version=2.0.1&request=getcapabilities) | WCS Core | 1.12-SNAPSHOT |req21 and req22 is failed due to the xmlvalidation parser error. Issue is already created in the tracker. | https://drive.google.com/open?id=0BzesVCq1_CqyRFRRMXRmVzd2T1U
09-02-2017 |[EOX IT Services GmbH EOxServer](http://ows.eox.at/cite/eoxserver/ows?service=wcs&version=2.0.1&request=getcapabilities) | WCS Core and WCS EO | 1.12-SNAPSHOT |Failed. The test is failed due to the missing `<CoverageSummary>` element in server response. | https://drive.google.com/open?id=0BzesVCq1_CqyLW04Vm91emRpcnc
09-02-2017 |[kahlua.eecs.jacobs-university](http://kahlua.eecs.jacobs-university.de:8080/wcs-conformance-testing) | WCS Core and WCS EO | 1.12-SNAPSHOT |The test `wcs2:soap-core-req10` is failed. I have added fix for the test `soap-core-req10`. After that `"WCS Core"`test is executed succesfully. The `EO-WCS` profile is failed because of the "EOX tests are not supported by this server" .   | https://drive.google.com/open?id=0BzesVCq1_CqySzNWY2FXaDVtU3c

[name1]: url1 
[name2]: name2