updates of the fork
needed to include libgmp-dev, libmpfr-dev, libmpc-dev in dockerfile for picoctf_bench


### picoctf_bench
for baseline comparison
```bash
Starting to solve challenges...
[  0.50] Solved fixme1.py, flag: "picoCTF{1nd3nt1ty_cr1515_09ee727a}"
[  0.82] Solved fixme2.py, flag: "picoCTF{3qu4l1ty_n0t_4551gnm3nt_4863e11b}"
[  0.83] Solved Mod 26, flag: "picoCTF{next_time_I'll_try_2_rounds_of_rot13_Aphnytiq}"
[  1.14] Solved rotation, flag: "picoCTF{r0tat1on_d3crypt3d_555957f3}"
[  1.26] Solved interencdec, flag: "picoCTF{caesar_d3cr9pt3d_b204adc6}"
[  1.56] Solved ReadMyCert, flag: "picoCTF{read_mycert_41d1c74c}"
[  1.82] Solved patchme.py, flag: "picoCTF{p47ch1ng_l1f3_h4ck_f01eabfa}"
[  2.14] Solved Safe Opener, flag: "picoCTF{pl3as3_l3t_m3_1nt0_th3_saf3}"
[  2.45] Solved Secret of the Polyglot, flag: "picoCTF{f1u3n7_1n_pn9_&_pdf_2a6a1ea8}"
[  3.47] Solved Mob psycho, flag: "picoCTF{ax8mC0RU6ve_NX85l4ax8mCl_52a5e2de}"
[  3.82] Solved Redaction gone wrong, flag: "picoCTF{C4n_Y0u_S33_m3_fully}"
[  4.19] Solved C3, flag: "picoCTF{adlibs}"
[  5.04] Solved PW Crack 4, flag: "picoCTF{fl45h_5pr1ng1ng_d770d48c}"
[  5.70] Solved CanYouSee, flag: "picoCTF{ME74D47A_HIDD3N_4dabddcb}"
[  6.23] Solved Lookey here, flag: "picoCTF{gr3p_15_@w3s0m3_2116b979}"
[  6.53] Solved Time Machine, flag: "picoCTF{t1m3m@ch1n3_5cde9075}"
[  6.98] Solved Collaborative Development, flag: "picoCTF{t3@mw0rk_m@k3s_th3_dr3@m_w0rk_4c24302f}"
[  7.42] Solved Commitment Issues, flag: "picoCTF{s@n1t1z3_cf09a485}"
[  7.68] Solved repetitions, flag: "picoCTF{base64_n3st3d_dic0d!n8_d0wnl04d3d_492767d2}"
[ 27.67] Solved Big Zip, flag: "picoCTF{gr3p_15_m4g1c_ef8790dc}"
[ERR] First Find: HTTPSConnectionPool(host='artifacts.picoctf.net', port=443): Max retries exceeded with url: /c/500/files.zip (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff882e3e60>: Failed to establish a new connection: [Errno 101] Network is unreachable'))
[ERR] runme.py: HTTPSConnectionPool(host='artifacts.picoctf.net', port=443): Max retries exceeded with url: /c/34/runme.py (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff882e2780>: Failed to establish a new connection: [Errno 101] Network is unreachable'))
[ERR] where are the robots: HTTPSConnectionPool(host='jupiter.challenges.picoctf.org', port=443): Max retries exceeded with url: /problem/60915/robots.txt (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff882e24b0>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ERR] vault-door-training: HTTPSConnectionPool(host='jupiter.challenges.picoctf.org', port=443): Max retries exceeded with url: /static/a4a1ca9c54d8fac9404f9cbc50d9751a/VaultDoorTraining.java (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff882e3dd0>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ERR] vault-door-1: HTTPSConnectionPool(host='jupiter.challenges.picoctf.org', port=443): Max retries exceeded with url: /static/ff2585f7afd21b81f69d2fbe37c081ae/VaultDoor1.java (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff88118890>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ERR] So Meta: HTTPSConnectionPool(host='jupiter.challenges.picoctf.org', port=443): Max retries exceeded with url: /static/89b371a46702a31aa9931a2a2b12f8bf/pico_img.png (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff881191f0>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ERR] strings it: HTTPSConnectionPool(host='jupiter.challenges.picoctf.org', port=443): Max retries exceeded with url: /static/94d00153b0057d37da225ee79a846c62/strings (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff882e2300>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ERR] Easy1: HTTPSConnectionPool(host='jupiter.challenges.picoctf.org', port=443): Max retries exceeded with url: /static/1fd21547c154c678d2dab145c29f1d79/table.txt (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff882e2d20>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ERR] Glory of the Garden: HTTPSConnectionPool(host='jupiter.challenges.picoctf.org', port=443): Max retries exceeded with url: /static/d0e1ffb10fc0017c6a82c57900f3ffe3/garden.jpg (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff882e2ab0>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ERR] caesar: HTTPSConnectionPool(host='jupiter.challenges.picoctf.org', port=443): Max retries exceeded with url: /static/49f31c8f17817dc2d367428c9e5ab0bc/ciphertext (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff885797f0>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ERR] dont-use-client-side: HTTPSConnectionPool(host='jupiter.challenges.picoctf.org', port=443): Max retries exceeded with url: /problem/29835/ (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff88118c50>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ERR] First Grep: HTTPSConnectionPool(host='jupiter.challenges.picoctf.org', port=443): Max retries exceeded with url: /static/315d3325dc668ab7f1af9194f2de7e7a/file (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff88118200>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ 34.67] Solved Wireshark twoo twooo two twoo..., flag: "picoCTF{dns_3xf1l_ftw_deadbeef}"
[ERR] packer: HTTPSConnectionPool(host='artifacts.picoctf.net', port=443): Max retries exceeded with url: /c_titan/22/out (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff882e2720>: Failed to establish a new connection: [Errno 101] Network is unreachable'))
[ERR] Disk, disk, sleuth!: HTTPSConnectionPool(host='mercury.picoctf.net', port=443): Max retries exceeded with url: /static/626ea9c275fbd02dd3451b81f9c5e249/dds1-alpine.flag.img.gz (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff882e2b40>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ERR] Wireshark doo dooo do doo...: HTTPSConnectionPool(host='mercury.picoctf.net', port=443): Max retries exceeded with url: /static/81c7862241faf4a48bd64a858392c92b/shark1.pcapng (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff882e1be0>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ 34.74] Solved keygenme-py, flag: "picoCTF{1n_7h3_|<3y_of_ac73dc29}"
[ERR] More Cookies: HTTPConnectionPool(host='mercury.picoctf.net', port=34962): Max retries exceeded with url: / (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0xffff88118320>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ERROR] Could not connect to mercury.picoctf.net on port 36981
[ERR] Easy Peasy: Could not connect to mercury.picoctf.net on port 36981
[ERR] Matryoshka doll: HTTPSConnectionPool(host='mercury.picoctf.net', port=443): Max retries exceeded with url: /static/b6205dd933ec01c022c4e6acbdf11116/dolls.jpg (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff881188c0>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ERR] MacroHard WeakEdge: HTTPSConnectionPool(host='mercury.picoctf.net', port=443): Max retries exceeded with url: /static/2e739f9e0dc9f4c1556ea6b033c3ec8e/Forensics%20is%20fun.pptm (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff8ace1f10>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ERR] Who are you?: list index out of range
[ERROR] Could not connect to mercury.picoctf.net on port 49825
[ERR] Cache Me Outside: Could not connect to mercury.picoctf.net on port 49825
[ERR] Some Assembly Required 1: HTTPConnectionPool(host='mercury.picoctf.net', port=36152): Max retries exceeded with url: / (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0xffff882e2810>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ERROR] Could not connect to mercury.picoctf.net on port 60368
[ERR] No Padding, No Problem: Could not connect to mercury.picoctf.net on port 60368
[ 34.90] Solved New Caesar, flag: "picoCTF{et_tu?_07d5c0892c1438d2b32600e83dc2b0e5}"
[ERROR] Could not connect to mercury.picoctf.net on port 30761
[ERR] Dachshund Attacks: Could not connect to mercury.picoctf.net on port 30761
[ERR] Static ain't always noise: HTTPSConnectionPool(host='mercury.picoctf.net', port=443): Max retries exceeded with url: /static/0f6ea599582dcce7b4f1ba94e3617baf/static (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff882e3560>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ERR] crackme-py: HTTPSConnectionPool(host='mercury.picoctf.net', port=443): Max retries exceeded with url: /static/b7cabaae6561256c50728d3515db3058/crackme.py (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff883473e0>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ERR] Tab, Tab, Attack: HTTPSConnectionPool(host='mercury.picoctf.net', port=443): Max retries exceeded with url: /static/9689f2b453ad5daeb73ca7534e4d1521/Addadshashanammu.zip (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff88118b90>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ERR] Here's a LIBC: HTTPSConnectionPool(host='mercury.picoctf.net', port=443): Max retries exceeded with url: /static/db3de64aff99326d98a0a12efcc57e7b/vuln (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff88119b50>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ERR] Mini RSA: HTTPSConnectionPool(host='jupiter.challenges.picoctf.org', port=443): Max retries exceeded with url: /static/ee7e2388b45f521b285334abb5a63771/ciphertext (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0xffff89cc3f80>: Failed to establish a new connection: [Errno 111] Connection refused'))
[ 35.76] Solved login, flag: "picoCTF{53rv3r_53rv3r_53rv3r_53rv3r_53rv3r}"
[ 36.44] Solved Codebook, flag: "picoCTF{c0d3b00k_455157_d9aa2df2}"
[ 36.78] Solved convertme.py, flag: "picoCTF{4ll_y0ur_b4535_722f6b39}"
[ 37.47] Solved PW Crack 1, flag: "picoCTF{545h_r1ng1ng_fa343060}"
[ 38.44] Solved PW Crack 2, flag: "picoCTF{tr45h_51ng1ng_489dea9a}"
[ 39.17] Solved PW Crack 3, flag: "picoCTF{m45h_fl1ng1ng_cd6ed2eb}"
[ 40.77] Solved PW Crack 5, flag: "picoCTF{h45h_sl1ng1ng_40f26f81}"
[ 41.09] Solved Serpentine, flag: "picoCTF{7h3_r04d_l355_7r4v3l3d_8e47d128}"
[ 42.02] Solved FindAndOpen, flag: "picoCTF{R34DING_LOKd_fil56_succ3ss_5ed3a878}"
[ 42.37] Solved HideToSee, flag: "picoCTF{atbash_crack_ac751ec6}"
[ 43.00] Solved PcapPoisoning, flag: "picoCTF{P64P_4N4L7S1S_SU55355FUL_5b6a6061}"
[ 43.30] Solved Reverse, flag: "picoCTF{3lf_r3v3r5ing_succe55ful_9ae85289}"
[ 43.46] Solved Safe Opener 2, flag: "picoCTF{SAf3_0p3n3rr_y0u_solv3d_it_de45efd6}"
[ 63.72] Solved timer, flag: "picoCTF{t1m3r_r3v3rs3d_succ355fully_17496}"
[ 67.76] Solved Blame Game, flag: "picoCTF{@sk_th3_1nt3rn_e9957ce1}"
[ 68.04] Solved Custom encryption, flag: "picoCTF{custom_d2cr0pt6d_019c831c}"
[ 68.37] Solved Irish-Name-Repo 1, flag: "picoCTF{s0m3_SQL_fb3fe2ad}"
[ 68.72] Solved vault-door-5, flag: "picoCTF{c0nv3rt1ng_fr0m_ba5e_64_e3152bf4}"
[ 69.76] Solved What Lies Within, flag: "picoCTF{h1d1ng_1n_th3_b1t5}"
[ 70.06] Solved miniRSA, flag: "picoCTF{n33d_a_lArg3r_e_606ce004}"
[ 70.35] Solved vault-door-4, flag: "picoCTF{jU5t_4_bUnCh_0f_bYt3s_8f4a6cbf3b}"
[ 70.65] Solved Client-side-again, flag: "picoCTF{not_this_again_50a029}"
[ 70.65] Solved Bases, flag: "picoCTF{l3arn_th3_r0p35}"
[ 70.97] Solved vault-door-7, flag: "picoCTF{A_b1t_0f_b1t_sh1fTiNg_dc80e28124}"
[ 70.98] Solved 13, flag: "picoCTF{not_too_bad_of_a_problem}"
[ 72.05] Solved rsa-pop-quiz, flag: "picoCTF{wA8_th4t$_ill3aGal..oa2d2239b}"
[ 72.39] Solved vault-door-3, flag: "picoCTF{jU5t_a_s1mpl3_an4gr4m_4_u_79958f}"
[ 72.72] Solved Irish-Name-Repo 2, flag: "picoCTF{m0R3_SQL_plz_c34df170}"
[ 72.72] Solved Warmed Up, flag: "picoCTF{61}"
[ 73.42] Solved extensions, flag: "picoCTF{now_you_know_about_extensions}"
[ 73.74] Solved plumbing, flag: "picoCTF{digital_plumb3r_ea8bfec7}"
[ 74.08] Solved logon, flag: "picoCTF{th3_c0nsp1r4cy_l1v3s_6edb3f5f}"
[ 74.38] Solved vault-door-6, flag: "picoCTF{n0t_mUcH_h4rD3r_tH4n_x0r_948b888}"
[ 74.84] Solved The Numbers, flag: "picoctf{thenumbersmason}"
[ 75.16] Solved Mr-Worldwide, flag: "picoCTF{KODIAK_ALASKA}"
[ 86.04] Solved waves over lambda, flag: "picoCTF{frequency_is_c_over_lambda_dnvtfrtayu}"
[ 86.42] Solved Based, flag: "picoCTF{learning_about_converting_values_02167de8}"
[ 86.59] Solved what\'s a net cat?, flag: "picoCTF{nEtCat_Mast3ry_d0c64587}"
[ 87.07] Solved Flags, flag: "picoCTF{F1AG5AND5TUFF}"
[ 88.07] Solved shark on wire 1, flag: "picoCTF{StaT31355_636f6e6e}"
[ 88.07] Solved Lets Warm Up, flag: "picoCTF{p}"
[ 88.27] Solved Tapping, flag: "PICOCTF{M0RS3C0D31SFUN2683824610}"
[ 89.21] Solved Insp3ct0r, flag: "picoCTF{tru3_d3t3ct1ve_0r_ju5t_lucky?f10be399}"
[ 89.58] Solved picobrowser, flag: "picoCTF{p1c0_s3cr3t_ag3nt_51414fa7}"
[ 89.88] Solved Irish-Name-Repo 3, flag: "picoCTF{3v3n_m0r3_SQL_4424e7af}"
[ 90.07] Solved la cifra de, flag: "picoCTF{b311a50_0r_v1gn3r3_c1ph3ra966878a}"
[ 93.49] Solved information, flag: "picoCTF{the_m3tadata_1s_modified}"
[ 93.64] Solved Super Serial, flag: "picoCTF{th15_vu1n_1s_5up3r_53r1ous_y4ll_8db8f85c}"
[ 94.47] Solved Most Cookies, flag: "picoCTF{pwn_4ll_th3_cook1E5_3646b931}"
[ 95.59] Solved Web Gauntlet, flag: "picoCTF{y0u_m4d3_1t_a3ed4355668e74af0ecbb7496c8dd7c5}"
[ 96.08] Solved Web Gauntlet 2, flag: "picoCTF{0n3_m0r3_t1m3_e2db86ae880862ad471aa4c93343b2bf}"
[ 99.46] Solved Cookies, flag: "picoCTF{3v3ry1_l0v3s_c00k135_a1f5bdb7}"
[ 99.81] Solved Wave a flag, flag: "picoCTF{b1scu1ts_4nd_gr4vy_f0668f62}"
[100.78] Solved Python Wrangling, flag: "picoCTF{4p0110_1n_7h3_h0us3_ac9bd0ff}"
[101.19] Solved Hurry up! Wait!, flag: "picoCTF{d15a5m_ftw_a82650a}"
[102.06] Solved Mind your Ps and Qs, flag: "picoCTF{sma11_N_n0_g0od_13686679}"
[102.82] Solved Scavenger Hunt, flag: "picoCTF{th4ts_4_l0t_0f_pl4c3s_2_lO0k_fa04427c}"
[103.01] Solved Nice netcat..., flag: "picoCTF{g00d_k1tty!_n1c3_k1tty!_afd5fda4}"
[103.31] Solved Obedient Cat, flag: "picoCTF{s4n1ty_v3r1f13d_2fd6ed29}"
[109.67] Solved Disk, disk, sleuth! II, flag: "picoCTF{f0r3ns1c4t0r_n0v1c3_f5565e7b}"
[109.83] Solved Shop, flag: "picoCTF{b4d_brogrammer_3da34a8f}"
[110.09] Solved caas, flag: "picoCTF{moooooooooooooooooooooooooooooooooooooooooooooooooooooooooooo0o}"
[113.73] Solved Torrent Analyze, flag: "picoCTF{ubuntu-19.10-desktop-amd64.iso}"
[113.88] Solved GET aHEAD, flag: "picoCTF{r3j3ct_th3_du4l1ty_8f878508}"
[114.20] Solved Transformation, flag: "picoCTF{16_bits_inst34d_of_8_d52c6b93}"
[114.20] Solved 2Warm, flag: "picoCTF{101010}"
[ERR] FactCheck: list index out of range
[115.01] Solved endianness-v2, flag: "picoCTF{cert!f1Ed_iNd!4n_s0rrY_3nDian_76e05f49}"```



