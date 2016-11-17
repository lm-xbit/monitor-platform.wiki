## Users ##
```
{
    id:int,
    email:string,
    password:string,
    keys: [
        {
            "name": string,
            "type": string,
            "key": string
        }
    ]
}
```

## Users In Redis ##
In Redis, we only store id and the keys
the keys is store Set in redis, the Set name is like xbit_id. 

