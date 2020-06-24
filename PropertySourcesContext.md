**Class**
PropertySourcesContext is a class that provides client to fetch spring cloud config server and set return data on Environment.

[readonly propertySources: PropertySources[];](#propertySources)

[static getInstance(interceptors?: ((req: AxiosRequestConfig) => AxiosRequestConfig)[]): PropertySourcesContext;](#getInstance)

[loadProperties$(): Observable<PropertySources[]>;](loadProperties$)


# Property
* [readonly propertySources: PropertySources[];](#propertySources)

# Static Method
* [static getInstance(interceptors?: ((req: AxiosRequestConfig) => AxiosRequestConfig)[]): PropertySourcesContext;](#getInstance)
    
# Method

* [loadProperties$(): Observable<PropertySources[]>;](#loadproperties)

---
## propertySources 
readonly PropertySources[];

This property represents the result fetched by client after response by configuration server.

## getInstance()
Create instance if not exist of class PropertySourcesContext.

static getInstance(interceptors?: ((req: AxiosRequestConfig) => AxiosRequestConfig)[]): PropertySourcesContext;

### Parameters
* interceptors 
  * Type: ((req: AxiosRequestConfig) => AxiosRequestConfig)[]
  * Description: Request Axios Interceptors to use during fetch data from spring cloud config server

### Return
* PropertySourcesContext

## loadProperties$()
Start client to perform fetch to spring cloud config server. 

loadProperties$(): Observable<PropertySources[]>;

### Return
* Observable<PropertySources[]>