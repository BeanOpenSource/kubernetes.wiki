[Link](../../blob/master/cmd/kubeadm/app/cmd/join.go) to file
The given CLI command:
```bash
kubeadm join --discovery-token abcdef.1234567890abcdef 1.2.3.4:6443
```


```go
func newCmdJoin(out io.Writer, joinOptions *joinOptions) *cobra.Command {}
```
The `newCmdJoin` function defined in the given file is responsible for creating a new command for the `kubeadm` tool, 
specifically for the "join" subcommand. The function takes in two parameters: an `io.Writer` to write output to the
console, and a pointer to a `joinOptions` struct, which holds all the options that are exposed via command line flags. 
When the given CLI command is hit, this function is called in
[cmd.go](../../blob/master/cmd/kubeadm/app/cmd/cmd.go#L87) and the value will be `os.Writer` and `nil`.

```go
joinRunner := workflow.NewRunner()
```
This line initializes a `Runner` struct with an empty slice of phases. The `Runner` struct is responsible for executing
the phases in the join command workflow in the correct order. To learn more about the phases executed in the join
command, check out the [kubeadm join documentation](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-join/)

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
This block use `cobra.Command` to creates subcommand `join` with the following properties:
- `Use`: The command name
- `Short`: A short description of what the command does
- `Long`: A longer description of what the command does
- `Args`: Constraints on the number of positional arguments the command accepts
- `RunE`: A function to be executed when the command is run

The `RunE` function passed in here is where the majority of the command's logic is defined.
To learn more about Command, check out [Cobra library](https://github.com/spf13/cobra)

The inside function passed into parameter RunE of cobra.Command:
>```go
>c, err := joinRunner.InitData(args)
>if err != nil {
>    return err
>}
>```
>This block calls the `InitData` function on the [`Runner` struct](../../blob/master/cmd/kubeadm/app/cmd/phases/workflow/runner.go), passing in the command's arguments. This function
>initializes the data that will be shared between the different phases of the join command workflow.
>The `runDataInitializer` function, which is set by calling the `SetDataInitializer` builder function at [line 223](../../blob/master/cmd/kubeadm/app/cmd/cmd.go#L223), is responsible
>for creating this shared data.\
>
>```go
>if err := joinRunner.Run(args); err != nil {
>    return err
>}
>```
>call receiver function Run to execute all phases in kubeadm workflow order (it's arranged from [line 215-219](../../blob/master/cmd/kubeadm/app/cmd/cmd.go#L219))
>
>```go
>  if data.cfg.ControlPlane != nil {
>      // outputs the join control plane done message and exit
>      etcdMessage := ""
>      if data.initCfg.Etcd.External == nil {
>          etcdMessage = "* A new etcd member was added to the local/stacked etcd cluster."
>      }
>
>      ctx := map[string]string{
>          "KubeConfigPath": kubeadmconstants.GetAdminKubeConfigPath(),
>          "etcdMessage":    etcdMessage,
>      }
>      if err := joinControPlaneDoneTemp.Execute(data.outputWriter, ctx); err != nil {
>          return err
>      }
>
>  } else {
>      // otherwise, if the node joined as a worker node;
>      // outputs the join done message and exit
>      fmt.Fprint(data.outputWriter, joinWorkerNodeDoneMsg)
>  }
>```
>check if the node is hosting a new control plane instance,\
>if true, and depending on the added node having a new etcd, we will assign a new etcd message to `ctx` and call the receiver
>function to replace these messages to output messages using [template](https://pkg.go.dev/text/template), \
>if false print done message

```go
addJoinConfigFlags(cmd.Flags(), joinOptions.externalcfg)
```
The `addJoinConfigFlags` function is called at [line 243](../../blob/master/cmd/kubeadm/app/cmd/cmd.go#L243) to add
additional flags to the `join` command. The first parameter passed to the function is the `cmd.Flags()`, which is a set
of flags for the command being defined. The second parameter is `joinOptions.externalcfg`, which is a struct that holds
configuration for joining a node to a cluster.

This function is responsible for adding flags like `--discovery-token` and `--control-plane` to the join command,
which can be used to specify the discovery token and the control plane endpoint.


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
`addJoinConfigFlags` function takes the address of type `FlagSet` as a parameter and define string flags with `StringVar` function

```go
addJoinOtherFlags(cmd.Flags(), joinOptions)
```
adds join flags that are not bound to a configuration file to the given FlagSet

The `addJoinOtherFlags` function is called at [line 287](../../blob/master/cmd/kubeadm/app/cmd/cmd.go#L287) to add
additional flags to the `join` command. The first parameter passed to the function is the `cmd.Flags()`, which is a set of 
flags for the command being defined. The second parameter is `&joinOptions`, which is a address of struct that holds options for
joining a node to a cluster.

This function is responsible for adding other flags that are not related to discovery token or control plane endpoint
like `--config` or `--ignore-preflight-errors` to the `join` command, which can be used to specify the config file or ignore
preflight errors during join process.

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
