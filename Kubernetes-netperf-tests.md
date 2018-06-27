 
* Install Go using the following command, Go is required because kubernetes test uses go scripts for communicating with the kube-manager. 
```
yum –y install go 
```
* Run the following command to download all packages required from k8s.io. 
```
go get k8s.io/... 
```
* Now set your Go path env using the following command. 
```
export GOPATH=~/go 
```
* Get netperf using the below  
```
go get github.com/kubernetes/perf-tests/... 
```
* Run using below 
```
cp ~/go/src/github.com/kubernetes/perf-tests/ ~/go/src/k8s.io/  
cd ~/go/src/k8s.io/perf-tests/network/benchmark/netperf   
go run launch.go -kubeConfig ~/.kube/config 
```
 
* This creates the netperf-latest.csv in the following path
```
~/go/src/github.com/kubernetes/perf-tests/network/benchmark/netperf/ 
```
 
* To plot the graphs,  
```
cp netperf-latest.csv plotperf/ 
make plot 
```
* This creates the *svg *png files to view 
 