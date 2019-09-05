# Setup

The first step is to define a connection query object. The `Instance` is the URL of your instance, ignoring `https://` and not including anything after the `/`. For example, if your dashboard is located at `https://example.compli.cloud/dashboard`, then your instance would be `example.compli.cloud`. The `Token` is a token for your API Client as configured in `Admin > App Settings > API Clients`.

#### Query: `Connection`
```
= [
    Instance="INSTANCE.compli.cloud",
    Token="TOKEN"
]
```

Once you have set this up, you will then use it to call CloudCompli library functions like:

#### Query: `Constituents`
```
CloudCompli.GetConstituents(Connection)
```

By convention, all CloudCompli Query Builder API functions accept a first parameter of `Connection`.

# API Functions