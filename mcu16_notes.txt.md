Welcome to the cad_scripts wiki!
- VNC copy/paste not working:
  Fix:
  /usr/bin/vncconfig -nowin -iconic

-CVS

/usr/bin/cvs -d :pserver:c34650:"dGOfX8478"@cad-cvs.microchip.com:2405/cvs_MCU16 login
"cvs login" from command prompt
CVS Root: :pserver:c34650@cad-cvs.microchip.com:2405/cvs_MCU16
Username: c34650
Password: dGOfX8478

cvs tag -F current <file_name>

$SESSION_MANAGER local/unix:@/tmp/.ICE-unix/14766,unix/unix:/tmp/.ICE-unix/14766

- Linux & DM Tools
echo $DESKTOP_SESSION -> Gnome or KDE
for mdm login error  unsetenv SESSION_MANAGER
"qnq" for license usage status in CHN farm
mdm sync -g -t Q1R2 vref_bg_supervisor_1p2_6_v2 i0
grep "^SE.*_F.*D.*_" -c clk_fracdiv_v1c0_CTS.v
mdm workspace create -g -t Q1R2 apr clk_fracdiv_v1d0 ${PROJ_USER}/mdm_iplib/clk_fracdiv_v1/clk_fracdiv_v1d0

xterm on server
vnc run -Ix xterm

- ICC2 commands list
list_blocks 
link_block 
copy_block -from_block p33a_top.design -to_block p33a_top_original.design

get_shapes * -> list all routes
change_selection [get_shapes *]
change_selection -add [get_vias *]
remove_physical_objects -> delete vias and routes in selection
write_routes -objects [get_selection] -output fp_pwr_ana_sig.tcl
set_attribute -objects [get_vias VIA_SA_13] -name owner -value [get_nets -design [current_block] -quiet adc2_agnd]
get_scenarios -filter active
get_scenarios -filter "hold && active"
change_selection [get_cells -hier -filter "ref_name=~pswitch*"]

route.common.eco_route_concurrent_redundant_via_effort_level  enum           low                 {}                  {}           low            block      normal     --
route.common.eco_route_concurrent_redundant_via_mode          enum           off                 {}                  {}           off            block      normal     --
connect_pg_net -net vdd [get_pins -filter "name=~VBP" -of_objects [get_cells -hierarchical *]]

set_max_capacitance 0.021875 [get_clocks {clk_fracdiv_src_clk}] -clock_path

add_buffer_on_route -repeater_distance_length_ratio 0.2 -first_distance_length_ratio 0.2 tst_scan_enable -lib_cell ts40n8kldst/SEL_BUF_S_2 -cell_prefix eco_cell_fanout_fix_ -punch_port

all_high_transitive_fanout -threshold 17 -nets

SPF netlist generation.
Extraction type : RCC
Corner : rcworst
Hierarchical Seperator : <.>
Design Specific VDD : port_vdd
Design Specific GND : port_gnd
Extraction Temp : 125
 
## Set Ref Libs
open_lib $DESIGN_LIBRARY
set_ref_lib -clear -library [current_lib]
set_ref_lib -ref_libs $REFERENCE_LIBRARY -library [current_lib]
save_lib 
close_lib

Report commands
set_app_options -name time.delay_calculation_style -value zero_interconnect
report_timing -to integer_div_reg_13_/D -delay_type min -nosplit -significant_digits 3
report_timing -to integer_div_reg_13_/D -delay_type min -nosplit -significant_digits 3 -attributes -input_pins -nets
report_design -routing
report_parasitic_parameters -corners {mission_mode_ffg_125c_cb scan_mode_ffg_125c_cb}
analyze_timing_correlation -work_dir /home/data/STX04cana0/users/c34650/v091/s1_apr9/STX04cana0/apr/work/PT_CORR_test -pt_exec_path /home/users/cad/bin/pt_shell -scenarios mission_mode_ssg_125c_cw -save_pt_session -pt_search_path $REFERENCE_LIBS_DC


Logfile surfing grep for:
"FLW-8000" (each step of the flow)
"QoR Summary" (corresponding to each flow step)

Open Design
open_lib p33a_top.ndm
list_blocks
open_block p33a_top_clock_opt_cts_no_exceptions_run.design
link -f

LVS command on ICC2
check_lvs -checks {all} -max_errors 200000 -open_reporting {detailed}
check_lvs -checks {short open} -check_top_level_blockages false -open_reporting detailed -max_errors 100000 
check_lvs -checks {all} -max_errors 200000 -open_reporting {detailed} -check_child_cells true
write_floorplan -objects [get_selection]

Calibredrv
calibredrv -dl /home/data/pdk/share/pve/drv/t90.layerprops p33ch_top.gds
calibredrv -dl /home/data/pdk/share/pve/drv/t40m6.layerprops

MCU16 projects
clk_fracdiv
/home/data/STX04cana0/clk_fracdiv_v1/users/c34650/fracdiv_eco/clk_fracdiv_v1/apr
ARA A4
/home/data/WACU0cana4/users/c34650/v000_ecos_A4/
/home/data/WACU0cana4/users/c34650/v002_A4_SO/
Perseus
/home/data/STX04cana0/users/c34650/v096/s2/streamout_PV/STX04cana0/pv/scripts
/home/data/STX04cana0/users/c34650/v096/s2/apr12_PV/STX04cana0/apr/scripts

Milkyway 
for ARA A4 REVID CELL
milkyway_icc +v 2012.06-SP5

Archive
setenv ARCHIVE_NOFINALDIRANALYSIS "n"

ECO freeze_silicon Programmable Spare cell flow (PSC)
set_attribute [get_lib_cell EEL_OAI21_CT_1] psc_type_id 1
set_attribute [get_lib_cell EEL_FILL_CT3] psc_type_id 1
set_attribute [get_cells -filter "ref_name=~EEL_FILL_CT3"] is_spare_cell true
set_app_options -name design.eco_freeze_silicon_mode -value true
source /home/data/STX04cana1/backend/netlist/v000/e1_apr1/ECO/spi1_320mhz_eco.tcl
set_app_options -name design.eco_freeze_silicon_mode -value false

route_eco remove_nets and vias
set_app_option_value -name design.remove_net_shapes -value true
