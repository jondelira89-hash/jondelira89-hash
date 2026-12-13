# Profile Verification — System Design Showcase

A prototype that pairs a Chrome Manifest V3 extension with a Python FastAPI
service for profile-image analysis. The browser component observes supported
profile pages and presents results from the separately deployed inference
service.

> This is a source-free, high-level overview. It does not disclose deployment
> configuration, user data, model weights, or proprietary implementation
> details. The project is a prototype, not a production identity or safety
> service.

## Architecture

```mermaid
sequenceDiagram
    participant Page as Supported profile page
    participant Extension as MV3 content script
    participant API as FastAPI service
    participant Assets as Image source
    participant Worker as Inference worker
    participant UI as Extension interface

    Page->>Extension: Relevant page changes
    Extension->>Extension: Debounce and inspect supported elements
    Extension->>API: Submit profile references for analysis
    API->>Assets: Retrieve required image assets
    Assets-->>API: Image responses
    API->>Worker: Run image checks and model inference
    Worker-->>API: Structured analysis result
    API-->>Extension: JSON response
    Extension->>UI: Display result
```

The browser extension separates page observation and presentation from
containerized inference. The service uses asynchronous HTTP handling for
network requests and moves CPU-intensive image processing and model execution
to worker threads so those tasks do not block the main asynchronous event loop.
The documented model stack includes OpenCV, DeepFace, ONNX Runtime, and a
FaceNet-family embedding model.

## Engineering considerations

- **Extension/backend separation:** browser integration remains lightweight
  while inference dependencies stay in a Python service.
- **Debounced page observation:** reduces repeated analysis requests when a
  dynamic page changes frequently.
- **Asynchronous asset retrieval:** fetches multiple image resources
  concurrently.
- **Inference isolation:** offloads synchronous image and model work from the
  async request loop.
- **Privacy as a design constraint:** project documentation describes
  in-memory image processing and avoiding persistent image storage. Any public
  privacy claim should be validated against deployment logging, proxies,
  temporary storage, and the full request lifecycle.

## Performance and limitations

The repository README reports results from a project-specific concurrency
benchmark, including inference latency measurements. Those results are not a
general service-level guarantee and should be reproduced on representative
hardware and workloads before being used as a headline metric.

The prototype depends on external page markup, image availability, model
behavior, and operator-managed service configuration. It should not be
presented as proof of identity, a substitute for user judgment, or a
production-grade trust and safety system.
