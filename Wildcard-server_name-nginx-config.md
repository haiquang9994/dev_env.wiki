### Wildcard config

```nginx
server {
    server_name *.domain.com;
}
```

### Regex subdomain
```nginx
server {
    server_name ~^([^\.]+)\.domain\.com$;
}
```

### Regex subdomain and variables
```nginx
server {
    server_name ~^(?<subdomain>[^\.]+)\.domain\.com$;

    # $subdomain
}
```