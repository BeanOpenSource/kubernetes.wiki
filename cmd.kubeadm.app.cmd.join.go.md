file path: cmd/kubeadm/app/cmd/join.go

```
func newCmdJoin(out io.Writer, joinOptions *joinOptions) *cobra.Command
```
define a function named newCmdJoin, function takes 2 parameters io.Write (to write to console) and address of joinOptions (object which holds all the options exposed via flags)

```
if joinOptions == nil {
    joinOptions = newJoinOptions()
}
```
check if the given joinOptions is null, if true initialize the default value

```
joinRunner := workflow.NewRunner()
```
initialize a Runner with an empty slice of Phase

```
cmd := &cobra.Command{
    Use:   "join [api-server-endpoint]",
    Short: "Run this on any machine you wish to join an existing cluster",
    Long:  joinLongDescription,
    RunE: func(cmd *cobra.Command, args []string) error { ... }
    // We accept the control-plane location as an optional positional argument
    Args: cobra.MaximumNArgs(1),
```
create new Command with a subcommand (Use), short description (Short), long description (Long), function going to be executed when we hit this subcommand and constraint about the (positional) argument

```
        c, err := joinRunner.InitData(args)
        if err != nil {
            return err
        }
```
call receiver function InitData to create shared data, return an error if any

```
        data := c.(*joinData)
```
use the asterisk operation to get value from the address

```
        if err := joinRunner.Run(args); err != nil {
            return err
        }
```
call receiver function Run to all phases, return error if err not null

```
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

```
addJoinConfigFlags(cmd.Flags(), joinOptions.externalcfg)
```
adds join flags bound to the config to the specified FlagSet

```
addJoinOtherFlags(cmd.Flags(), joinOptions)
```
adds join flags that are not bound to a configuration file to the given FlagSet

```
joinRunner.AppendPhase(phases.NewPreflightPhase())
joinRunner.AppendPhase(phases.NewControlPlanePreparePhase())
joinRunner.AppendPhase(phases.NewCheckEtcdPhase())
joinRunner.AppendPhase(phases.NewKubeletStartPhase())
joinRunner.AppendPhase(phases.NewControlPlaneJoinPhase())
```
adds the given phase to the ordered sequence of phases managed by the runner.

```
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

```
joinRunner.BindToCommand(cmd)
```
binds the Runner to kubeadm join command by altering \
command help, adding --skip-phases flag and by adding phases subcommands

```
return cmd
```
return subcommand join