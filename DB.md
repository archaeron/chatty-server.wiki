```haskell
data Channel = Channel
    {
        channelName :: String,
        channelGroup :: DefaultKey Group
    }

data Group = Group
    {
        groupName :: String
    }

data User = User
    {
        userName :: String,
        userEmail :: String
    }

data Message =
      TextMessage TextMessage
    | CodeMessage CodeMessage
    | FormulaMessage FormulaMessage
    | FileUpload FileUpload
```