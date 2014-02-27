[<< Back to Annotation](Annotation-API) <br/>
[<< Back to GET /annotation/](GET--annotation)

**Notes**
* The following curls are referring to localhost:8080 as the tests have been carried out in development/testing mode. To test against a deployed instance, localhost will need to be replaces with the right IP or server name.
* For the following curls commands to work it is also necessary to enable the api key '_testkey_'

1) Returns a maximum of 10 Annotations

    curl -i -X GET http://localhost:8080/s/annotation \
        --header "Content-Type: application/json" \
        --data '{"apiKey":"testkey"}'

2) Returns a maximum of 20 Annotations

    curl -i -X GET http://localhost:8080/s/annotation \
        --header "Content-Type: application/json" \
        --data '{"apiKey":"testkey","max":"20"}'

3) Returns second page of Annotations (10 items max per page)

    curl -i -X GET http://localhost:8080/s/annotation \
        --header "Content-Type: application/json" \
        --data '{"apiKey":"testkey","max":"10","offset":"2"}'

4) Returns a maximum of 10 Annotations targeting the resource [http://www.jbiomedsem.com/content/2/S2/S4](http://www.jbiomedsem.com/content/2/S2/S4) or any of its fragments

    curl -i -X GET http://localhost:8080/s/annotation \
        --header "Content-Type: application/json" \
        --data '{"apiKey":"testkey","tgtUrl":"http://www.jbiomedsem.com/content/2/S2/S4" }'

5) Returns a maximum of 10 Annotations targeting the resource [http://www.jbiomedsem.com/content/2/S2/S4](http://www.jbiomedsem.com/content/2/S2/S4) but NOT any of its fragments

    curl -i -X GET http://localhost:8080/s/annotation \
        --header "Content-Type: application/json" \
        --data '{"apiKey":"testkey","tgtUrl":"http://www.jbiomedsem.com/content/2/S2/S4","tgtFgt":"false"}'

5) Returns a maximum of 10 Annotations targeting the resource [http://www.jbiomedsem.com/content/2/S2/S4](http://www.jbiomedsem.com/content/2/S2/S4) but NOT any of its fragments

    curl -i -X GET http://localhost:8080/s/annotation \
        --header "Content-Type: application/json" \
        --data '{"apiKey":"testkey","tgtUrl":"http://www.jbiomedsem.com/content/2/S2/S4","tgtFgt":"false"}'

6) Returns (a maximum of 10) Annotations along with their context

    curl -i -X GET http://localhost:8080/s/annotation \
        --header "Content-Type: application/json" \
        --data '{"apiKey":"testkey","outCmd":"context"}'

7) Returns (a maximum of 10) Annotations framed

    curl -i -X GET http://localhost:8080/s/annotation \
        --header "Content-Type: application/json" \
        --data '{"apiKey":"testkey","outCmd":"frame"}'

8) Returns (a maximum of 10) Annotations including the Graph details. _Note that framing cannot be used with Named Graphs representation_. 

    curl -i -X GET http://localhost:8080/s/annotation \
        --header "Content-Type: application/json" \
        --data '{"apiKey":"testkey","incGph":"true"}'