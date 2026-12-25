1. 导入仓库 GPG 公钥（用于 APT 签名校验）

curl -fsSL https://cstkingkey.github.io/debian-repo/debian-v3-gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/debian-v3-rebuild.gpg

2. 添加 DEB822 格式软件源（.sources）

sudo tee /etc/apt/sources.list.d/debian-v3-rebuild.sources > /dev/null << 'EOF'
Types: deb
URIs: https://cstkingkey.github.io/debian-repo
Suites: trixie
Components: main
Architectures: amd64
Signed-By: /usr/share/keyrings/debian-v3-rebuild.gpg
EOF

3. 设置 APT 优先级（Pin-Priority）并更新验证

sudo tee /etc/apt/preferences.d/debian-v3-rebuild.pref > /dev/null << 'EOF'
Package: *
Pin: release o=Debian13-V3-Rebuild
Pin-Priority: 600
EOF
 
