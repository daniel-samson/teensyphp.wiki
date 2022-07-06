To configure nginx, you need to pass the url query param into your index.php:

```nginx
location / {
  if (!-e $request_filename){
    rewrite ^/(.*) /index.php?url=$1 break;
  }
}
```