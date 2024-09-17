Welcome to the Projects wiki!
**Step 1** -  Install Cuda



**Step 2 **- At path /etc/fstab comment the line “swapoff” or we can just use the command 

`sudo swapoff -a`

![image](https://github.com/user-attachments/assets/6066bfec-b4c6-46db-bd88-d675145b3afc)






**Step 3 **- Choose hostname at path 

`vim /etc/hostname`

 



**Step 4 **- Install containerd (it is the alternative of docker . it also has daemon of docker) by running following command one by one.

`wget https://github.com/containerd/nerdctl/releases/download/v1.7.5/nerdctl-full-1.7.5-linux-amd64.tar.gz`


`tar Cxzvvf /usr/local nerdctl-full-1.7.5-linux-amd64.tar.gz`

`sudo systemctl enable --now containerd`

`sudo systemctl enable --now buildkit`


`sudo mkdir -p /etc/containerd/`

`containerd config default | sudo tee /etc/containerd/config.toml`

`sudo sed -i 's/SystemdCgroup \= false/SystemdCgroup \= true/g' /etc/containerd/config`

`sudo systemctl restart containerd`




**Step 5** - Installing Kubernetes . All commands to be run one by one.



`sudo apt-get update`

`sudo apt-get install -y apt-transport-https ca-certificates curl gpg`

`sudo mkdir -p -m 755 /etc/apt/keyrings`

`#keycreation`
`curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg`

`#upfate key in list`
`echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list`

`sudo apt-get update`
`#update kubedm , kubelet , kubectl`
`sudo apt-get install -y kubelet kubeadm kubectl`

`sudo systemctl enable --now kubelet`



**Step 6** - Initializing the Kubernetes cluster on the master node



`sudo kubeadm config images pull`

`sudo kubeadm init --pod-network-cidr=10.10.0.0/16`

`mkdir -p $HOME/.kube`

`sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config`

`sudo chown $(id -u):$(id -g) $HOME/.kube/config`



**Step 7 **- Installing Calico through manifest file



`kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.25.0/manifests/calico.yaml`

`curl https://raw.githubusercontent.com/projectcalico/calico/v3.27.2/manifests/calico.yaml -O kubectl apply -f calico.yaml`


**Step 8 **- Untainting master and worker node (in end - means untaint and no - means taint)

`kubectl taint nodes anton node-role.kubernetes.io/master:NoSchedule-`

`kubectl taint nodes dgx1 node-role.kubernetes.io/control-plane:NoSchedule-`







**Step 9 **- Install Helm

`wget https://get.helm.sh/helm-v3.9.3-linux-amd64.tar.gz`

`tar xvf helm-v3.9.3-linux-amd64.tar.gz`

`sudo mv linux-amd64/helm /usr/local/bin`

`rm helm-v3.9.3-linux-amd64.tar.gz`

`rm -rf linux-amd64`

`helm version`




**Step 10** - Nvidia GPU Operator Installation

`helm repo add nvidia https://helm.ngc.nvidia.com/nvidia \`
    `&& helm repo update`
    
`apt update`

`helm repo update`

`helm  install --wait --generate-name \`
     `-n gpu-operator --create-namespace \`
      `nvidia/gpu-operator \`
      `--set driver.enabled=false \`
      `--set toolkit.enabled=false    `




Resolving GPU Operator issue’s

Check if GPU operator is comming using command

helm list -n gpu-operator

and if it’s not coming refer 

https://enterprise-support.nvidia.com/s/article/GPU-Operator-Installation-Failed-Clean-Uninstallation-process-Auto-and-Manual 



Config to check job using nvidia-smi command
![image](https://github.com/user-attachments/assets/a84299f6-6cc2-4325-b656-0fd5153a64c8)





In case pod’s are not coming up after performing all steps . refer below attached video













Running the script so that GPU’s Never go down after reboot



`disabled_plugins = []imports = []oom_score = 0plugin_dir = ""required_plugins = []root = "/var/lib/containerd"state = "/run/containerd"temp = ""version = 2`
`[cgroup]  path = ""`
`[debug]  address = ""  format = ""  gid = 0  level = ""  uid = 0`
`[grpc]  address = "/run/containerd/containerd.sock"  gid = 0  max_recv_message_size = 16777216  max_send_message_size = 16777216  tcp_address = ""  tcp_tls_ca = ""  tcp_tls_cert = ""  tcp_tls_key = ""  uid = 0`
`[metrics]  address = ""  grpc_histogram = false`
`[plugins]`
`[plugins."io.containerd.gc.v1.scheduler"]    deletion_threshold = 0    mutation_threshold = 100    pause_threshold = 0.02    schedule_delay = "0s"    startup_delay = "100ms"`
`[plugins."io.containerd.grpc.v1.cri"]    cdi_spec_dirs = ["/etc/cdi", "/var/run/cdi"]    device_ownership_from_security_context = false    disable_apparmor = false    disable_cgroup = false    disable_hugetlb_controller = true    disable_proc_mount = false    disable_tcp_service = true    drain_exec_sync_io_timeout = "0s"    enable_cdi = false    enable_selinux = false    enable_tls_streaming = false    enable_unprivileged_icmp = false    enable_unprivileged_ports = false    ignore_deprecation_warnings = []    ignore_image_defined_volumes = false    image_pull_progress_timeout = "5m0s"    image_pull_with_sync_fs = false    max_concurrent_downloads = 3    max_container_log_line_size = 16384    netns_mounts_under_state_dir = false    restrict_oom_score_adj = false    sandbox_image = "registry.k8s.io/pause:3.8"    selinux_category_range = 1024    stats_collect_period = 10    stream_idle_timeout = "4h0m0s"    stream_server_address = "127.0.0.1"    stream_server_port = "0"    systemd_cgroup = false    tolerate_missing_hugetlb_controller = true    unset_seccomp_profile = ""`
`[plugins."io.containerd.grpc.v1.cri".cni]      bin_dir = "/opt/cni/bin"      conf_dir = "/etc/cni/net.d"      conf_template = ""      ip_pref = ""      max_conf_num = 1      setup_serially = false`
`[plugins."io.containerd.grpc.v1.cri".containerd]      default_runtime_name = "nvidia"      disable_snapshot_annotations = true      discard_unpacked_layers = false      ignore_blockio_not_enabled_errors = false      ignore_rdt_not_enabled_errors = false      no_pivot = false      snapshotter = "overlayfs"`
`[plugins."io.containerd.grpc.v1.cri".containerd.default_runtime]        base_runtime_spec = ""        cni_conf_dir = ""        cni_max_conf_num = 0        container_annotations = []        pod_annotations = []        privileged_without_host_devices = false        privileged_without_host_devices_all_devices_allowed = false        runtime_engine = ""        runtime_path = ""        runtime_root = ""        runtime_type = ""        sandbox_mode = ""        snapshotter = ""`
`[plugins."io.containerd.grpc.v1.cri".containerd.default_runtime.options]`
`[plugins."io.containerd.grpc.v1.cri".containerd.runtimes]`
`[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.nvidia]          base_runtime_spec = ""          cni_conf_dir = ""          cni_max_conf_num = 0          container_annotations = []          pod_annotations = []          privileged_without_host_devices = false          privileged_without_host_devices_all_devices_allowed = false          runtime_engine = ""          runtime_path = ""          runtime_root = ""          runtime_type = "io.containerd.runc.v2"          sandbox_mode = "podsandbox"          snapshotter = ""`
`[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.nvidia.options]            BinaryName = "/usr/bin/nvidia-container-runtime"            CriuImagePath = ""            CriuPath = ""            CriuWorkPath = ""            IoGid = 0            IoUid = 0            NoNewKeyring = false            NoPivotRoot = false            Root = ""            ShimCgroup = ""            SystemdCgroup = true`
`[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.nvidia-cdi]          base_runtime_spec = ""          cni_conf_dir = ""          cni_max_conf_num = 0          container_annotations = []          pod_annotations = []          privileged_without_host_devices = false          privileged_without_host_devices_all_devices_allowed = false          runtime_engine = ""          runtime_path = ""          runtime_root = ""          runtime_type = "io.containerd.runc.v2"          sandbox_mode = "podsandbox"          snapshotter = ""`
`[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.nvidia-cdi.options]            BinaryName = "/usr/local/nvidia/toolkit/nvidia-container-runtime.cdi"            CriuImagePath = ""            CriuPath = ""            CriuWorkPath = ""            IoGid = 0            IoUid = 0            NoNewKeyring = false            NoPivotRoot = false            Root = ""            ShimCgroup = ""            SystemdCgroup = true`
`[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.nvidia-legacy]          base_runtime_spec = ""          cni_conf_dir = ""          cni_max_conf_num = 0          container_annotations = []          pod_annotations = []          privileged_without_host_devices = false          privileged_without_host_devices_all_devices_allowed = false          runtime_engine = ""          runtime_path = ""          runtime_root = ""          runtime_type = "io.containerd.runc.v2"          sandbox_mode = "podsandbox"          snapshotter = ""`
`[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.nvidia-legacy.options]            BinaryName = "/usr/local/nvidia/toolkit/nvidia-container-runtime.legacy"            CriuImagePath = ""            CriuPath = ""            CriuWorkPath = ""            IoGid = 0            IoUid = 0            NoNewKeyring = false            NoPivotRoot = false            Root = ""            ShimCgroup = ""            SystemdCgroup = true`
`[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]          base_runtime_spec = ""          cni_conf_dir = ""          cni_max_conf_num = 0          container_annotations = []          pod_annotations = []          privileged_without_host_devices = false          privileged_without_host_devices_all_devices_allowed = false          runtime_engine = ""          runtime_path = ""          runtime_root = ""          runtime_type = "io.containerd.runc.v2"          sandbox_mode = "podsandbox"          snapshotter = ""`
`[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]            BinaryName = ""            CriuImagePath = ""            CriuPath = ""            CriuWorkPath = ""            IoGid = 0            IoUid = 0            NoNewKeyring = false            NoPivotRoot = false            Root = ""            ShimCgroup = ""            SystemdCgroup = true`
`[plugins."io.containerd.grpc.v1.cri".containerd.untrusted_workload_runtime]        base_runtime_spec = ""        cni_conf_dir = ""        cni_max_conf_num = 0        container_annotations = []        pod_annotations = []        privileged_without_host_devices = false        privileged_without_host_devices_all_devices_allowed = false        runtime_engine = ""        runtime_path = ""        runtime_root = ""        runtime_type = ""        sandbox_mode = ""        snapshotter = ""`
`[plugins."io.containerd.grpc.v1.cri".containerd.untrusted_workload_runtime.options]`
`[plugins."io.containerd.grpc.v1.cri".image_decryption]      key_model = "node"`
`[plugins."io.containerd.grpc.v1.cri".registry]      config_path = ""`
`[plugins."io.containerd.grpc.v1.cri".registry.auths]`
`[plugins."io.containerd.grpc.v1.cri".registry.configs]`
`[plugins."io.containerd.grpc.v1.cri".registry.headers]`
`[plugins."io.containerd.grpc.v1.cri".registry.mirrors]`
`[plugins."io.containerd.grpc.v1.cri".x509_key_pair_streaming]      tls_cert_file = ""      tls_key_file = ""`
`[plugins."io.containerd.internal.v1.opt"]    path = "/opt/containerd"`
`[plugins."io.containerd.internal.v1.restart"]    interval = "10s"`
`[plugins."io.containerd.internal.v1.tracing"]    sampling_ratio = 1.0    service_name = "containerd"`
`[plugins."io.containerd.metadata.v1.bolt"]    content_sharing_policy = "shared"`
`[plugins."io.containerd.monitor.v1.cgroups"]    no_prometheus = false`
`[plugins."io.containerd.nri.v1.nri"]    disable = true    disable_connections = false    plugin_config_path = "/etc/nri/conf.d"    plugin_path = "/opt/nri/plugins"    plugin_registration_timeout = "5s"    plugin_request_timeout = "2s"    socket_path = "/var/run/nri/nri.sock"`
`[plugins."io.containerd.runtime.v1.linux"]    no_shim = false    runtime = "runc"    runtime_root = ""    shim = "containerd-shim"    shim_debug = false`
`[plugins."io.containerd.runtime.v2.task"]    platforms = ["linux/amd64"]    sched_core = false`
`[plugins."io.containerd.service.v1.diff-service"]    default = ["walking"]`
`[plugins."io.containerd.service.v1.tasks-service"]    blockio_config_file = ""    rdt_config_file = ""`
`[plugins."io.containerd.snapshotter.v1.aufs"]    root_path = ""`
`[plugins."io.containerd.snapshotter.v1.blockfile"]    fs_type = ""    mount_options = []    root_path = ""    scratch_file = ""`
`[plugins."io.containerd.snapshotter.v1.btrfs"]    root_path = ""`
`[plugins."io.containerd.snapshotter.v1.devmapper"]    async_remove = false    base_image_size = ""    discard_blocks = false    fs_options = ""    fs_type = ""    pool_name = ""    root_path = ""`
`[plugins."io.containerd.snapshotter.v1.native"]    root_path = ""`
`[plugins."io.containerd.snapshotter.v1.overlayfs"]    mount_options = []    root_path = ""    sync_remove = false    upperdir_label = false`
`[plugins."io.containerd.snapshotter.v1.zfs"]    root_path = ""`
`[plugins."io.containerd.tracing.processor.v1.otlp"]    endpoint = ""    insecure = false    protocol = ""`
`[plugins."io.containerd.transfer.v1.local"]    config_path = ""    max_concurrent_downloads = 3    max_concurrent_uploaded_layers = 3`
`[[plugins."io.containerd.transfer.v1.local".unpack_config]]      differ = ""      platform = "linux/amd64"      snapshotter = "overlayfs"`
`[proxy_plugins]`
`[stream_processors]`
`[stream_processors."io.containerd.ocicrypt.decoder.v1.tar"]    accepts = ["application/vnd.oci.image.layer.v1.tar+encrypted"]    args = ["--decryption-keys-path", "/etc/containerd/ocicrypt/keys"]    env = ["OCICRYPT_KEYPROVIDER_CONFIG=/etc/containerd/ocicrypt/ocicrypt_keyprovider.conf"]    path = "ctd-decoder"    returns = "application/vnd.oci.image.layer.v1.tar"`
`[stream_processors."io.containerd.ocicrypt.decoder.v1.tar.gzip"]    accepts = ["application/vnd.oci.image.layer.v1.tar+gzip+encrypted"]    args = ["--decryption-keys-path", "/etc/containerd/ocicrypt/keys"]    env = ["OCICRYPT_KEYPROVIDER_CONFIG=/etc/containerd/ocicrypt/ocicrypt_keyprovider.conf"]    path = "ctd-decoder"    returns = "application/vnd.oci.image.layer.v1.tar+gzip"`
`[timeouts]  "io.containerd.timeout.bolt.open" = "0s"  "io.containerd.timeout.metrics.shimstats" = "2s"  "io.containerd.timeout.shim.cleanup" = "5s"  "io.containerd.timeout.shim.load" = "5s"  "io.containerd.timeout.shim.shutdown" = "3s"  "io.containerd.timeout.task.state" = "2s"`
`[ttrpc]  address = ""  gid = 0  uid = 0`




**Resources **

https://drive.google.com/drive/folders/1ThJytA6PTL0gF2DCacE1EqLhE03VLDkD 

