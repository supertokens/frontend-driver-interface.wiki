API blocks

## user
```
{
  id: string,
  email: string
}
```

## access token
```
- value: access token
- domain: based on core config
- path: based on core config
- secure: based on core config
- httpOnly: true
- expiry: based on core config
- sameSite:
    - CDI version < 2.0: none
    - CDI version >= 2.0: based on core config
```

## refresh token
```
- value: refresh token
- domain: based on core config
- path: based on core config
- secure: based on core config
- httpOnly: true
- expiry: based on core config
- sameSite:
    - CDI version < 2.0: none
    - CDI version >= 2.0: based on core config
```

## id refresh token
```
- value: id refresh token
- domain: based on core config
- path: based on core config
- secure: based on core config
- httpOnly: true
- expiry: based on core config
- sameSite:
    - CDI version < 2.0: none
    - CDI version >= 2.0: based on core config
```