[Link](../../blob/master/cmd/kubeadm/app/cmd/join.go) to file
The given CLI command: 
```bash
kubeadm join --discovery-token abcdef.1234567890abcdef 1.2.3.4:6443
```


```go
func newCmdJoin(out io.Writer, joinOptions *joinOptions) *cobra.Command {}
```
Define a function named newCmdJoin, function takes 2 parameters io.Write (to write to console) and address of 
joinOptions (object which holds all the options exposed via flags). If the given CLI command is hit, this function is called in 
[cmd.go](../../blob/master/cmd/kubeadm/app/cmd/cmd.go#L87) and the value will be os.Writer and nil.

```go
joinRunner := workflow.NewRunner()
```
Initialize a Runner with an empty slice of Phase\
To learn more about phases executed in join cmd, check out [kubeadm join documentation](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-join/)

```go
cmd := &cobra.Command{
    Use:   "join [api-server-endpoint]",
    Short: "Run this on any machine you wish to join an existing cluster",
    Long:  joinLongDescription,
    // We accept the control-plane location as an optional positional argument
    Args: cobra.MaximumNArgs(1),
    RunE: func(cmd *cobra.Command, args []string) error { /* ... */ }
}
```
Create new Command with a subcommand (Use), short description (Short), long description (Long), function going to be executed when we hit this subcommand and constraint about the (positional) argument\
To learn more about Command, check out [Cobra library](https://github.com/spf13/cobra)

The inside function passed into parameter RunE of cobra.Command:
```go
c, err := joinRunner.InitData(args)
if err != nil {
    return err
}
```
call receiver function InitData which triggers runDataInitializer, a function that is set by calling builder function 
SetDataInitializer at [line 223](../../blob/master/cmd/kubeadm/app/cmd/cmd.go#L223) to create shared data

```go
if err := joinRunner.Run(args); err != nil {
    return err
}
```
call receiver function Run to execute all phases in kubeadm workflow order (it's arranged from [line 215-219](../../blob/master/cmd/kubeadm/app/cmd/cmd.go#L219))

```go
  if data.cfg.ControlPlane != nil {
      // outputs the join control plane done message and exit
      etcdMessage := ""
      if data.initCfg.Etcd.External == nil {
          etcdMessage = "* A new etcd member was added to the local/stacked etcd cluster."
      }
  
      ctx := map[string]string{
          "KubeConfigPath": kubeadmconstants.GetAdminKubeConfigPath(),
          "etcdMessage":    etcdMessage,
      }
      if err := joinControPlaneDoneTemp.Execute(data.outputWriter, ctx); err != nil {
          return err
      }
  
  } else {
      // otherwise, if the node joined as a worker node;
      // outputs the join done message and exit
      fmt.Fprint(data.outputWriter, joinWorkerNodeDoneMsg)
  }
```
check if the node is hosting a new control plane instance,\
if true, and depending on the added node having a new etcd, we will assign a new etcd message to ctx and call the receiver
function to replace these messages to output messages using [template](https://pkg.go.dev/text/template), \
if false print done message

```go
addJoinConfigFlags(cmd.Flags(), joinOptions.externalcfg)
```
the function is called in [line 243](../../blob/master/cmd/kubeadm/app/cmd/cmd.go#L87) to add flags into the join command, in order to expose it to user and help process join workflows. 
```go
func addJoinConfigFlags(flagSet *flag.FlagSet, cfg *kubeadmapiv1.JoinConfiguration) {
	flagSet.StringVar(
		&cfg.NodeRegistration.Name, options.NodeName, cfg.NodeRegistration.Name,
		`Specify the node name.`,
	)
	flagSet.StringVar(
		&cfg.ControlPlane.CertificateKey, options.CertificateKey, cfg.ControlPlane.CertificateKey,
		"Use this key to decrypt the certificate secrets uploaded by init.",
	)
	//... other flags
	cmdutil.AddCRISocketFlag(flagSet, &cfg.NodeRegistration.CRISocket)
}
```
function `addJoinConfigFlags` takes the address of type FlagSet as a parameter and define string flags with `StringVar` function

```go
addJoinOtherFlags(cmd.Flags(), joinOptions)
```
adds join flags that are not bound to a configuration file to the given FlagSet

```go
joinRunner.AppendPhase(phases.NewPreflightPhase())
joinRunner.AppendPhase(phases.NewControlPlanePreparePhase())
joinRunner.AppendPhase(phases.NewCheckEtcdPhase())
joinRunner.AppendPhase(phases.NewKubeletStartPhase())
joinRunner.AppendPhase(phases.NewControlPlaneJoinPhase())
```
adds the following phases and their sibling to the ordered sequence of phases managed by the runner:
- preflight
- control-plane-prepare
    - /download-certs
    - /certs
    - /kubeconfig
    - /control-plane
- kubelet-start
- control-plane-join
    - /etcd
    - /update-status
    - /mark-control-plane

```go
joinRunner.SetDataInitializer(func(cmd *cobra.Command, args []string) (workflow.RunData, error) {
    data, err := newJoinData(cmd, args, joinOptions, out, kubeadmconstants.GetAdminKubeConfigPath())
    if err != nil {
        return nil, err
    }
    // If the flag for skipping phases was empty, use the values from config
    if len(joinRunner.Options.SkipPhases) == 0 {
        joinRunner.Options.SkipPhases = data.cfg.SkipPhases
    }
    return data, nil
})
```
sets the data builder function, the runner will use that \
both when running the entire workflow or single phases

```go
joinRunner.BindToCommand(cmd)
```
binds the Runner to the kubeadm join command by altering \
command help, adding --skip-phases flag and by adding phases subcommands
