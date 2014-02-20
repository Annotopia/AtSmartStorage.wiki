#### Returns a maximum of 10 Annotations

    curl -i -X POST http://localhost:8080/storage/annotation \
        --header "Content-Type: application/json" \
        --data '{"apiKey":"testkey"}'

#### Returns a maximum of 20 Annotations

    curl -i -X POST http://localhost:8080/storage/annotation \
        --header "Content-Type: application/json" \
        --data '{"apiKey":"testkey","max":"20"}'

#### Returns second page of Annotations (10 items max per page)

    curl -i -X POST http://localhost:8080/storage/annotation \
        --header "Content-Type: application/json" \
        --data '{"apiKey":"testkey","max":"10","offset":"2"}'

#### Returns a maximum of 10 Annotations targeting the resource [http://www.jbiomedsem.com/content/2/S2/S4](http://www.jbiomedsem.com/content/2/S2/S4) or any of its fragments

    curl -i -X POST http://localhost:8080/storage/annotation \
        --header "Content-Type: application/json" \
        --data '{"apiKey":"testkey","tgtUrl":"http://www.jbiomedsem.com/content/2/S2/S4" }'

#### Returns a maximum of 10 Annotations targeting the resource [http://www.jbiomedsem.com/content/2/S2/S4](http://www.jbiomedsem.com/content/2/S2/S4) but NOT any of its fragments

    curl -i -X POST http://localhost:8080/storage/annotation \
        --header "Content-Type: application/json" \
        --data '{"apiKey":"testkey","tgtUrl":"http://www.jbiomedsem.com/content/2/S2/S4","tgtFgt":"false"}'