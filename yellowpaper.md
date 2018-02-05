DISCLOSURE: _I am hardly a developer, so this is still very much a work in progress. These steps should eventually be done in some succinct and secure way which enables all steps to be done at the same time._ 

### Basic Steps (High Level):

1) Plug in USB - encrypt this USB, if possible

2) Query this USB for UUID- using CLI this can be done through Mac command line using this command - `system_profiler SPUSBDataType` - which returns alot of information about any external volumes which are currently connected (not sure if this is JSON format?) 

3) Parse this for UUID, return hash of value

4) At some point, the program should have user create a password- stored locally. 

5) Run a SHA-256 hash of the concatenated strings from UUID and user generated password, respectively. 

6) Run API to connect to ethereum blockchain using this 64 character (256-bit) string as your private key. Probably will use MyEtherWallet's open source API's for this, at least at first. 


