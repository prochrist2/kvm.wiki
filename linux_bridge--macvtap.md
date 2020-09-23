    <interface type='network'>
      <mac address='52:54:00:42:ea:88'/>
      <source network='default'/>
      <model type='virtio'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x03' function='0x0'/>
    </interface>


    <interface type='network'>
      <mac address='52:54:00:42:ea:88'/>
      <source network='default_ens33'/>
      <model type='virtio'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x03' function='0x0'/>
    </interface>


    <interface type='direct'>
      <mac address='52:54:00:42:ea:88'/>
      <source dev='ens33' mode='bridge'/>
      <model type='virtio'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x03' function='0x0'/>
    </interface>