# Additional data types in application context. #

```go

type RequestMetaData struct {
  ReqID      int32  // one of RequestsID*
  PlatformID int32  // one of PlatromID*
  SessionID  string // can be empty
}
```

```go

type ResponseMetaData struct {
  ReqID      int32  // one of RequestsID for which response sent. If equal 0, then this event from the server
  ErrCode    int32  // if equal 0, then there is no error occured 
  ErrMsg     string 
}
```