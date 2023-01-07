[Link](../../blob/master/cmd/kubeadm/app/cmd/join.go) to file
The given CLI command: `kubeadm join --discovery-token abcdef.1234567890abcdef 1.2.3.4:6443`

```go
func newCmdJoin(out io.Writer, joinOptions *joinOptions) *cobra.Command {}
```
Define a function named newCmdJoin, this function takes 2 parameters io.Write (to write to console) and address of 
joinOptions (object which holds all the options exposed via flags). If the given CLI command is hit, this function is called in 
[cmd.go](../../blob/master/cmd/kubeadm/app/cmd/cmd.go#L87) and the value will be os.Writer and nil.

```go
if joinOptions == nil {
    joinOptions = newJoinOptions()
}
joinRunner := workflow.NewRunner()
```
initialize a Runner with an empty slice of Phase

```go
cmd := &cobra.Command{
    Use:   "join [api-server-endpoint]",
    Short: "Run this on any machine you wish to join an existing cluster",
    Long:  joinLongDescription,
    // We accept the control-plane location as an optional positional argument
    Args: cobra.MaximumNArgs(1),
    RunE: func(cmd *cobra.Command, args []string) error { ... }
}
```
create new Command with a subcommand (Use), short description (Short), long description (Long), function going to be executed when we hit this subcommand, and constraint about the (positional) argument

To learn more about Command, check out [Cobra library](https://github.com/spf13/cobra)

Inside function passed into parameter RunE of cobra.Command:
```go
c, err := joinRunner.InitData(args)
if err != nil {
    return err
}
```
call receiver function InitData which triggers runDataInitializer, a function which is set by calling the builder function 
SetDataInitializer at [line 223](../../blob/master/cmd/kubeadm/app/cmd/cmd.go#L223) to create shared data

```go
        data := c.(*joinData)
```
use the asterisk operation to get value from the address

```go
        if err := joinRunner.Run(args); err != nil {
            return err
        }
```
call receiver function Run to all phases, return an error if err not null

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

        return nil
    },
```
check if the node is hosting a new control plane instance,\
if true check if the node has etcd if true assign a new etcd message to ctx and call the receiver function of a new control plane instance, \
if false print done message

```go
addJoinConfigFlags(cmd.Flags(), joinOptions.externalcfg)
```
adds join flags bound to the config to the specified FlagSet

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

To learn more about phases in join cmd, check out [kubeadm join documentation](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-join/)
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
sets the data builder function, that will be used by the runner \
both when running the entire workflow or single phases

```go
joinRunner.BindToCommand(cmd)
```
binds the Runner to kubeadm join command by altering \
command help, adding --skip-phases flag and by adding phases subcommands
