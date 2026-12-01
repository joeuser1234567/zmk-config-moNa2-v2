if(CONFIG_SHIELD_MONA2_R AND CONFIG_ZMK_BLE)
  target_sources(app PRIVATE src/bt_profile_layers.c)
endif()
