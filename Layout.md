# Layout

Drynx is divided in different folders that organize source code by categories.

### Folder structure

    .
    ├── lib                            # Tools and utilities for protocols, services and apps
        ├──  encoding                  # All encodings for the operations
    ├── protocols                      # Contains all the building blocks
    ├── services                       # Contains services (aggregation of building blocks)
        ├──  api.go                    # Client-side (querier)
        ├──  api_skipchain.go          # Client-side (skipchain)
        ├──  service.go                # Server-side (querier)
        ├──  service_skipchain.go      # Server-side (skipchain)
        ├──  service_data_provider.go  # Server-side (data provider)
    ├── simul                          # Code for simulating Drynx in different environments
        ├──  runfiles        # .toml files that allow setting up different simulations
        ├──  test_data       # Files with runtime data (.csv)
    ├── LICENSE
    └── README.md