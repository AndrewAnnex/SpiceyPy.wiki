**Function Name**: name of the `*_c.c` function, in SpiceyPy the function is called without the `*_c.c`. For example `b1900_c` is called in SpiceyPy as: `SpiceyPy.b1900()`.

**Written**: Yes if the function wrapper is written, No if it is not written

**Tested**: Yes if the function has been tested or is known to work, No if otherwise. In general however non-tested functions probably work and won't cause a crash unless the user does something completely unwise. Please let us know if a function listed as tested works for you or not!

**Issues**: Issues or notes for functions.

Function Name | Written | Tested | Issues |
----|-----|----|----
[APPNDC](http://naif.jpl.nasa.gov/pub/naif/toolkit_docs/C/cspice/appndc_c.html)| No | No | Cells not working yet.
APPNDD_C| No | No | Cells not working yet.
APPNDI_C| No | No | Cells not working yet.
AXISAR_C| Yes | No |
B1900_C| Yes | Yes |
B1950_C| Yes | Yes |
BADKPV_C| Yes | No |
BODC2N_C| Yes | No |
BODC2S_C| Yes | No |
BODDEF_C| Yes | No |
BODFND_C| Yes | Yes |
BODN2C_C| Yes | Yes |
BODS2C_C| Yes | No |
BODVAR_C| Yes | No |
BODVCD_C| Yes | Yes |
BODVRD_C| Yes | Yes |
BRCKTD_C| Yes | Yes |
BRCKTI_C| Yes | Yes |
BSCHOC_C| Yes | No |
BSCHOI_C| Yes | No |
BSRCHC_C| Yes | Yes |
BSRCHD_C| Yes | Yes |
BSRCHI_C| Yes | Yes |
CARD_C| No | No | Cells, not working yet
CGV2EL_C| Yes | No |
CHKIN_C| Yes | No |
CHKOUT_C| Yes | No |
CIDFRM_C| Yes | No |
CKCLS_C| Yes | No |
CKCOV_C| No | No | Cells, not working yet
CKGP_C| Yes | No |
CKGPAV_C| Yes | No |
CKLPF_C| Yes | No |
CKOBJ_C| No | No | Cells, not working yet
CKOPN_C| Yes | No |
CKUPF_C| Yes | No |
CKW01_C| Yes | No |
CKW02_C| Yes | No |
CKW03_C| Yes | No |
CKW05_C| No | No | Ck05 type not made yet
CLIGHT_C| Yes | No |
CLPOOL_C| Yes | No |
CMPRSS_C| Yes | No |
CNMFRM_C| Yes | No |
CONICS_C| Yes | No |
CONVRT_C| Yes | Yes |
COPY_C| No | No | Cells, not working yet
CPOS_C| Yes | No |
CPOSR_C| Yes | No |
CVPOOL_C| Yes | No |
CYLLAT_C| Yes | No |
CYLREC_C| Yes | No |
CYLSPH_C| Yes | No |
DAFAC_C| No | No |
DAFBBS_C| Yes | No |
DAFBFS_C| Yes | No |
DAFCLS_C| Yes | No |
DAFCS_C| Yes | No |
DAFDC_C| Yes | No |
DAFEC_C| No | No |
DAFFNA_C| Yes | No |
DAFFPA_C| Yes | No |
DAFGDA_C| Yes | No |
DAFGN_C| Yes | No |
DAFGS_C| No | No |
DAFGSR_C| No | No |
DAFOPR_C| Yes | No |
DAFOPW_C| Yes | No |
DAFPS_C| Yes | No |
DAFRDA_C| No | No | Deprecated function
DAFRFR_C| Yes | No |
DAFRS_C| Yes | No |
DAFUS_C| No | No |
DASAC_C| No | No |
DASCLS_C| Yes | No |
DASEC_C| No | No |
DASOPR_C| Yes | No |
DCYLDR_C| Yes | No |
DELTET_C| Yes | No |
DET_C| Yes | No |
DGEODR_C| Yes | No |
DIAGS2_C| Yes | No |
DIFF_C| No | No | Cells
DLATDR_C| Yes | No |
DP2HX_C| Yes | Yes (ish) | you must add 1 to lenout for it to work properly, so string length may need to be handled with some process that adds one to the length or removes the user from making the decision entirely may be what causes certain strings to fail
DPGRDR_C| Yes | No |
DPMAX_C| Yes | No |
DPMIN_C| Yes | No |
DPR_C| Yes | Yes |
DRDCYL_C| Yes | No |
DRDGEO_C| Yes | No |
DRDLAT_C| Yes | No |
DRDPGR_C| Yes | No |
DRDSPH_C| Yes | No |
DSPHDR_C| Yes | No |
DTPOOL_C| Yes | No |
DUCRSS_C| Yes | No |
DVCRSS_C| Yes | No |
DVDOT_C| Yes | No |
DVHAT_C| Yes | No |
DVNORM_C| Yes | No |
DVPOOL_C| Yes | No |
DVSEP_C| Yes | No |
EDLIMB_C| Yes | No |
EKACEC_C| Yes | No |
EKACED_C| Yes | No |
EKACEI_C| Yes | No |
EKACLC_C| Yes | No |
EKACLD_C| Yes | No |
EKACLI_C| Yes | No |
EKAPPR_C| Yes | No |
EKBSEG_C| Yes | No |
EKCCNT_C| Yes | No |
EKCII_C| No | No |
EKCLS_C| Yes | No |
EKDELR_C| Yes | No |
EKFFLD_C| Yes | No |
EKFIND_C| Yes | No |
EKGC_C| Yes | No |
EKGD_C| Yes | No |
EKGI_C| Yes | No |
EKIFLD_C| No | No |
EKINSR_C| Yes | No |
EKLEF_C| Yes | No |
EKNELT_C| Yes | No |
EKNSEG_C| Yes | No |
EKNTAB_C| Yes | No |
EKOPN_C| Yes | No |
EKOPR_C| Yes | No |
EKOPS_C| Yes | No |
EKOPW_C| Yes | No |
EKPSEL_C| No | No |
EKRCEC_C| No | No |
EKRCED_C| No | No |
EKRCEI_C| No | No |
EKSSUM_C| No | No |
EKTNAM_C| No | No |
EKUCEC_C| No | No |
EKUCED_C| No | No |
EKUCEI_C| No | No |
EKUEF_C| Yes | No |
EL2CGV_C| Yes | No |
ELEMC_C| No | No |
ELEMD_C| No | No |
ELEMI_C| No | No |
EQSTR_C| Yes | No |
ERRACT_C| Yes | Yes | new method for dealing with returned strings/buffers, but action must be a binary string!
ERRCH_C| Yes | Yes |
ERRDEV_C| No | No |
ERRDP_C| Yes | No |
ERRINT_C| Yes | No |
ERRPRT_C| No | No |
ESRCHC_C| No | No |
ET2LST_C| Yes | No |
ET2UTC_C| Yes | No |
ETCAL_C| Yes | No |
EUL2M_C| Yes | No |
EUL2XF_C| Yes | No |
EXISTS_C| Yes | No |
EXPOOL_C| Yes | No |
FAILED_C| Yes | No |
FRAME_C| Yes | Yes |
FRINFO_C| Yes | No |
FRMNAM_C| Yes | No |
FTNCLS_C| Yes | No |
FURNSH_C| Yes | Yes |
GCPOOL_C| Yes | No |
GDPOOL_C| Yes | No |
GEOREC_C| Yes | No |
GETCML_C| No | No | Not really needed in python?
GETELM_C| No | No | Cells not working yet
GETFAT_C| Yes | No |
GETFOV_C| Yes | Yes |
GETMSG_C| Yes | No |
GFBAIL_C| Yes | No |
GFCLRH_C| Yes | No |
GFDIST_C| No | No | Cells not working yet
GFEVNT_C| No | No | Cells not working yet, also callbacks?
GFFOVE_C| No | No | Cells not working yet, also callbacks?
GFINTH_C| Yes | No |
GFOCCE_C| No | No | Cells not working yet, also callbacks?
GFOCLT_C| No | No | Cells not working yet
GFPOSC_C| No | No | Cells not working yet
GFREFN_C| Yes | No |
GFREPF_C| Yes | No |
GFREPI_C| No | No | Cells
GFREPU_C| Yes | No |
GFRFOV_C| No | No | Cells
GFRR_C| No | No | Cells
GFSEP_C| No | No | Cells
GFSNTC_C| No | No | Cells
GFSSTP_C| Yes | No |
GFSTEP_C| Yes | No |
GFSUBC_C| No | No | Cells
GFTFOV_C| No | No | Cells
GFUDS_C| No | No | Cells
GIPOOL_C| Yes | Yes |
GNPOOL_C| No | No |
HALFPI_C| Yes | Yes |
HX2DP_C| Yes | No |
IDENT_C| Yes | Yes |
ILLUM_C| Yes | No |
ILUMIN_C| Yes | Yes |
INEDPL_C| Yes | No |
INELPL_C| Yes | No |
INRYPL_C| Yes | No |
INSRTC_C| No | No | No Cells yet
INSRTD_C| No | No | No Cells yet
INSRTI_C| No | No | No Cells yet
INTER_C| No | No | No Cells yet
INTMAX_C| Yes | Yes |
INTMIN_C| Yes | Yes |
INVERT_C| Yes | No |
INVORT_C| Yes | No |
ISORDV_C| Yes | No |
ISRCHC_C| No | No |
ISRCHD_C| Yes | No |
ISRCHI_C| Yes | No |
ISROT_C| Yes | No |
ISWHSP_C| Yes | No |
J1900_C| Yes | Yes |
J1950_C| Yes | Yes |
J2000_C| Yes | Yes |
J2100_C| Yes | Yes |
JYEAR_C| Yes | Yes |
KCLEAR_C| Yes | Yes |
KDATA_C| Yes | No |
KINFO_C| Yes | No |
KTOTAL_C| Yes | Yes |
KXTRCT_C| No | No | Not needed
LASTNB_C| Yes | No |
LATCYL_C| Yes | No |
LATREC_C| Yes | No |
LATSPH_C| Yes | No |
LCASE_C| Yes | No |
LDPOOL_C| Yes | Yes |
LMPOOL_C| No | No | 2d char arrays, possible can write this now...
LPARSE_C| No | No |
LPARSM_C| No | No |
LPARSS_C| No | No |
LSPCN_C| Yes | No |
LSTLEC_C| No | No | Function not completely written
LSTLED_C| No | No |
LSTLEI_C| No | No |
LSTLTC_C| No | No |
LSTLTD_C| No | No |
LSTLTI_C| No | No |
LTIME_C| Yes | No |
LX4DEC_C| Yes | No |
LX4NUM_C| Yes | No |
LX4SGN_C| Yes | No |
LX4UNS_C| Yes | No |
LXQSTR_C| Yes | No |
M2EUL_C| Yes | No |
M2Q_C| Yes | No |
MATCHI_C| Yes | No |
MATCHW_C| Yes | No |
MAXD_C| No | No | Not needed, odd function
MAXI_C| No | No | Not needed, odd function
MEQU_C| Yes | Yes |
MEQUG_C| Yes | Yes |
MIND_C| No | No | Not needed, odd function
MINI_C| No | No | Not needed, odd function
MTXM_C| Yes | Yes |
MTXMG_C| Yes | No |
MTXV_C| Yes | No |
MTXVG_C| Yes | Yes |
MXM_C| Yes | Yes |
MXMG_C| Yes | Yes |
MXMT_C| Yes | Yes |
MXMTG_C| Yes | Yes |
MXV_C| Yes | No |
MXVG_C| Yes | Yes |
NAMFRM_C| Yes | No |
NCPOS_C| Yes | No |
NCPOSR_C| Yes | No |
NEARPT_C| Yes | No |
NPEDLN_C| Yes | Yes |
NPELPT_C| Yes | No |
NPLNPT_C| Yes | Yes |
NVC2PL_C| Yes | Yes |
NVP2PL_C| Yes | No |
ORDC_C| No | No |
ORDD_C| No | No |
ORDI_C| No | No |
ORDERC_C| Yes | No |
ORDERD_C| Yes | No |
ORDERI_C| Yes | Yes |
OSCELT_C| Yes | No |
PCKCOV_C| No | No | Cells, not working yet
PCKFRM_C| No | No | Cells, not working yet
PCKLOF_C| Yes | No |
PCKUOF_C| Yes | No |
PCPOOL_C| Yes | No |
PDPOOL_C| Yes | No |
PGRREC_C| Yes | No |
PI_C| Yes | Yes |
PIPOOL_C| Yes | No |
PJELPL_C| Yes | No |
PL2NVC_C| Yes | Yes |
PL2NVP_C| Yes | No |
PL2PSV_C| Yes | No |
POS_C| Yes | Yes |
POSR_C| Yes | Yes |
PROMPT_C| No | No | Not needed
PROP2B_C| Yes | No |
PRSDP_C| Yes | No |
PRSINT_C| Yes | No |
PSV2PL_C| Yes | No |
PUTCML_C| No | No |
PXFORM_C| Yes | No |
Q2M_C| Yes | Yes |
QDQ2AV_C| Yes | No |
QXQ_C| Yes | No |
RADREC_C| Yes | No |
RAV2XF_C| Yes | No |
RAXISA_C| Yes | No |
RDTEXT_C| Yes | No |
RECCYL_C| Yes | Yes |
RECGEO_C| Yes | Yes |
RECLAT_C| Yes | No |
RECPGR_C| Yes | No |
RECRAD_C| Yes | No |
RECSPH_C| Yes | No |
REMOVC_C| No | No |
REMOVD_C| No | No |
REMOVI_C| No | No |
REORDC_C| No | No |
REORDD_C| No | No |
REORDI_C| No | No |
REORDL_C| No | No |
REPMC_C| No | No |
REPMCT_C| No | No |
REPMD_C| No | No |
REPMF_C| No | No |
REPMI_C| No | No |
REPMOT_C| No | No |
RESET_C| Yes | No |
RETURN_C| No | No | Not that important I think
ROTATE_C| Yes | No |
ROTMAT_C| Yes | No |
ROTVEC_C| Yes | No |
RPD_C| Yes | Yes |
RQUAD_C| Yes | Yes |
SAELGV_C| Yes | No |
SCARD_C| No | No |
SCDECD_C| Yes | No |
SCE2C_C| Yes | No |
SCE2S_C| Yes | No |
SCE2T_C| Yes | No |
SCENCD_C| Yes | No |
SCFMT_C| Yes | No |
SCPART_C| Yes | No |
SCS2E_C| Yes | No |
SCT2E_C| Yes | No |
SCTIKS_C| Yes | No |
SDIFF_C| No | No | Cells, not working yet
SET_C| No | No | Cells, not working yet
SETMSG_C| Yes | No |
SHELLC_C| Yes | No | Not Working, mutable char arrays are currently a problem
SHELLD_C| Yes | No |
SHELLI_C| Yes | No |
SIGERR_C| Yes | No |
SINCPT_C| Yes | Yes |
SIZE_C| No | No |
SPD_C| Yes | Yes |
SPHCYL_C| Yes | Yes |
SPHLAT_C| Yes | Yes |
SPHREC_C| Yes | Yes |
SPK14A_C| No | No |
SPK14B_C| No | No |
SPK14E_C| No | No |
SPKACS_C| No | No |
SPKAPO_C| No | No |
SPKAPP_C| No | No |
SPKAPS_C| No | No |
SPKCLS_C| Yes | No |
SPKCOV_C| No | No | Cells
SPKEZ_C| Yes | No |
SPKEZP_C| Yes | No |
SPKEZR_C| Yes | No |
SPKGEO_C| Yes | No |
SPKGPS_C| Yes | No |
SPKLEF_C| Yes | No |
SPKLTC_C| Yes | No |
SPKOBJ_C| No | No | Cells, not working yet
SPKOPA_C| No | No |
SPKOPN_C| No | No |
SPKPDS_C| No | No |
SPKPOS_C| No | No |
SPKSSB_C| No | No |
SPKSUB_C| No | No |
SPKUDS_C| No | No |
SPKUEF_C| No | No |
SPKW02_C| No | No |
SPKW03_C| No | No |
SPKW05_C| No | No |
SPKW08_C| No | No |
SPKW09_C| No | No |
SPKW10_C| No | No |
SPKW12_C| No | No |
SPKW13_C| No | No |
SPKW15_C| No | No |
SPKW17_C| No | No |
SPKW18_C| No | No |
SRFREC_C| Yes | No |
SRFXPT_C| Yes | No |
SSIZE_C| No | No |
STELAB_C| Yes | No |
STPOOL_C| Yes | No |
STR2ET_C| Yes | Yes |
SUBPNT_C| Yes | No |
SUBPT_C| Yes | No |
SUBSLR_C| Yes | No |
SUBSOL_C| Yes | No |
SUMAD_C| Yes | Yes |
SUMAI_C| Yes | Yes |
SURFNM_C| Yes | No |
SURFPT_C| Yes | No |
SURFPV_C| Yes | No |
SWPOOL_C| Yes | No |
SXFORM_C| Yes | No |
SZPOOL_C| Yes | Yes |
TIMDEF_C| Yes | No |
TIMOUT_C| Yes | No |
TIPBOD_C| Yes | No |
TISBOD_C| Yes | No |
TKVRSN_C| Yes | Yes |
TPARSE_C| Yes | No |
TPICTR_C| Yes | No |
TRACE_C| Yes | No |
TRCOFF_C| Yes | No |
TSETYR_C| Yes | No |
TWOPI_C| Yes | Yes |
TWOVEC_C| Yes | No |
TYEAR_C| Yes | No |
UCASE_C| Yes | Yes |
UCRSS_C| Yes | No |
UDDC_C| No | No | callback
UDDF_C| No | No | callback
UNION_C| No | No | cells
UNITIM_C| Yes | No |
UNLOAD_C| Yes | No |
UNORM_C| Yes | Yes |
UNORMG_C| Yes | Yes |
UTC2ET_C| Yes | No |
VADD_C| Yes | Yes |
VADDG_C| Yes | Yes |
VALID_C| No | No | Cells
VCRSS_C| Yes | Yes |
VDIST_C| Yes | Yes |
VDISTG_C| Yes | No |
VDOT_C| Yes | No |
VDOTG_C| Yes | No |
VEQU_C| Yes | Yes |
VEQUG_C| Yes | Yes |
VHAT_C| Yes | Yes |
VHATG_C| Yes | Yes |
VLCOM3_C| Yes | No |
VLCOM_C| Yes | No |
VLCOMG_C| Yes | No |
VMINUG_C| Yes | No |
VMINUS_C| Yes | No |
VNORM_C| Yes | Yes |
VNORMG_C| Yes | No |
VPACK_C| Yes | Yes |
VPERP_C| Yes | Yes |
VPRJP_C| Yes | Yes |
VPRJPI_C| Yes | Yes |
VPROJ_C| Yes | Yes |
VREL_C| Yes | Yes |
VRELG_C| Yes | No |
VROTV_C| Yes | Yes | Just a note: halfpi is not exactly reprentable in IEEE 754 notation,
VSCL_C| Yes | No |
VSCLG_C| Yes | No |
VSEP_C| Yes | No |
VSEPG_C| Yes | No |
VSUB_C| Yes | No |
VSUBG_C| Yes | No |
VTMV_C| Yes | No |
VTMVG_C| Yes | No |
VUPACK_C| Yes | Yes |
VZERO_C| Yes | Yes |
VZEROG_C| Yes | Yes |
WNCARD_C| No | No |
WNCOMD_C| No | No |
WNCOND_C| No | No |
WNDIFD_C| No | No |
WNELMD_C| No | No |
WNEXPD_C| No | No |
WNEXTD_C| No | No |
WNFETD_C| No | No |
WNFILD_C| No | No |
WNFLTD_C| No | No |
WNINCD_C| No | No |
WNINSD_C| No | No |
WNINTD_C| No | No |
WNRELD_C| No | No |
WNSUMD_C| No | No |
WNUNID_C| No | No |
WNVALD_C| No | No |
XF2EUL_C| Yes | No |
XF2RAV_C| Yes | No |
XPOSE6_C| Yes | No |
XPOSE_C| Yes | Yes |
XPOSEG_C| Yes | No |