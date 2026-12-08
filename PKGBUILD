# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-libnet-base
pkgver=0.0.1
pkgrel=1
pkgdesc='ChromiumOS network primitive library (libnet-base)'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform2/+/HEAD/net-base'
license=('BSD-3-Clause')
depends=('cros-libchrome' 'cros-libbrillo' 'gcc-libs' 'glibc' 'c-ares' 'cros-minijail')
makedepends=('clang' 'cros-common-mk' 'git' 'gn' 'lld' 'llvm' 'compiler-rt' 'ninja' 'pkgconf' 'python' 'cros-dbus-client-headers' )
options=('!lto')

_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  local base=""
  [[ -n "${CROS_LOCAL_SRC:-}" ]] || return 0
  base="$(cd "${startdir:-$PWD}" && cd "${CROS_LOCAL_SRC}" 2>/dev/null && pwd)" || return 0
  [[ -d "${base}/tree/src/platform2/net-base" ]] && _local_src_dir="${base}/tree/src/platform2"
  [[ -z "${_local_src_dir}" && -d "${base}/src/platform2/net-base" ]] && _local_src_dir="${base}/src/platform2"
  [[ -z "${_local_src_dir}" && -d "${base}/platform2/net-base" ]] && _local_src_dir="${base}/platform2"
  return 0
}

_resolve_local_src
if [[ -n "${_local_src_dir}" ]]; then
  source=(
    '0001-fix-ares-getsock-deprecation.patch'
  )
  sha256sums=(
    'SKIP'
  )
else
  source=(
    'platform2::git+https://chromium.googlesource.com/chromiumos/platform2.git#branch=main'
    '0001-fix-ares-getsock-deprecation.patch'
  )
  sha256sums=(
    'SKIP'
    'SKIP'
  )
fi

_net_base_headers=(
  'ares_interface.h'
  'attribute_list.h'
  'byte_utils.h'
  'control_netlink_attribute.h'
  'dns_client.h'
  'generic_netlink_message.h'
  'http_url.h'
  'ip_address.h'
  'ip_address_utils.h'
  'ipv4_address.h'
  'ipv6_address.h'
  'log_watcher.h'
  'mac_address.h'
  'netlink_attribute.h'
  'netlink_manager.h'
  'netlink_message.h'
  'netlink_packet.h'
  'netlink_sock_diag.h'
  'netlink_socket.h'
  'network_config.h'
  'network_priority.h'
  'proc_fs_stub.h'
  'process_manager.h'
  'rtnl_handler.h'
  'rtnl_listener.h'
  'rtnl_message.h'
  'socket.h'
  'socket_forwarder.h'
  'technology.h'
)

prepare() {
  local src_dir="${srcdir}/platform2"

  _resolve_local_src
  [[ -z "${_local_src_dir}" ]] || src_dir="${_local_src_dir}"

  rm -rf "${srcdir}/work"
  mkdir -p "${srcdir}/work"

  install -Dm644 "${src_dir}/LICENSE" "${srcdir}/work/LICENSE"
  tar -C "${src_dir}/net-base" \
    --exclude='./.git' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    --exclude='*.pyo' \
    -cf - . | tar -C "${srcdir}/work" -xf -

  patch -Np1 -d "${srcdir}/work" -i "${srcdir}/0001-fix-ares-getsock-deprecation.patch"

  mkdir -p "${srcdir}/work/chromeos-headers/net-base"
  local header
  for header in "${_net_base_headers[@]}"; do
    sed '/.pb.h/! s:net-base/:chromeos/net-base/:g' \
      "${srcdir}/work/${header}" \
      > "${srcdir}/work/chromeos-headers/net-base/${header}"
  done
}

build() {
  # Build images can ship protobuf.pc and protobuf-lite.pc with a Conflicts
  # rule for identical versions; the conflict is spurious for our builds.
  export PKG_CONFIG_IGNORE_CONFLICTS=1
  # libc++ no longer pulls <cstring> in transitively.
  export CXXFLAGS="${CXXFLAGS:-} -include cstring -include cstdint"

  cd "${srcdir}/work"
  export CC=clang
  export CXX=clang++
  export AR=llvm-ar

  rm -rf "${srcdir}/out"
  platform2-arch-build \
    --pkg net-base \
    --src "${srcdir}/work" \
    --out "${srcdir}/out" \
    --libdir /usr/lib \
    --use-flags "" \
    --action deviterate \
    -- libnet-base libnet-base_pc
}

package() {
  # Deterministic, explicit installation only: NO `if` blocks, NO `|| true`.
  install -Dm755 "${srcdir}/out/out/Default/lib/libnet-base.so" \
    "${pkgdir}/usr/lib/libnet-base.so"
  install -Dm644 "${srcdir}/out/out/Default/obj/net-base/libnet-base.pc" \
    "${pkgdir}/usr/lib/pkgconfig/libnet-base.pc"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/ares_interface.h" \
    "${pkgdir}/usr/include/chromeos/net-base/ares_interface.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/attribute_list.h" \
    "${pkgdir}/usr/include/chromeos/net-base/attribute_list.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/byte_utils.h" \
    "${pkgdir}/usr/include/chromeos/net-base/byte_utils.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/control_netlink_attribute.h" \
    "${pkgdir}/usr/include/chromeos/net-base/control_netlink_attribute.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/dns_client.h" \
    "${pkgdir}/usr/include/chromeos/net-base/dns_client.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/generic_netlink_message.h" \
    "${pkgdir}/usr/include/chromeos/net-base/generic_netlink_message.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/http_url.h" \
    "${pkgdir}/usr/include/chromeos/net-base/http_url.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/ip_address.h" \
    "${pkgdir}/usr/include/chromeos/net-base/ip_address.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/ip_address_utils.h" \
    "${pkgdir}/usr/include/chromeos/net-base/ip_address_utils.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/ipv4_address.h" \
    "${pkgdir}/usr/include/chromeos/net-base/ipv4_address.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/ipv6_address.h" \
    "${pkgdir}/usr/include/chromeos/net-base/ipv6_address.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/log_watcher.h" \
    "${pkgdir}/usr/include/chromeos/net-base/log_watcher.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/mac_address.h" \
    "${pkgdir}/usr/include/chromeos/net-base/mac_address.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/netlink_attribute.h" \
    "${pkgdir}/usr/include/chromeos/net-base/netlink_attribute.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/netlink_manager.h" \
    "${pkgdir}/usr/include/chromeos/net-base/netlink_manager.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/netlink_message.h" \
    "${pkgdir}/usr/include/chromeos/net-base/netlink_message.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/netlink_packet.h" \
    "${pkgdir}/usr/include/chromeos/net-base/netlink_packet.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/netlink_sock_diag.h" \
    "${pkgdir}/usr/include/chromeos/net-base/netlink_sock_diag.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/netlink_socket.h" \
    "${pkgdir}/usr/include/chromeos/net-base/netlink_socket.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/network_config.h" \
    "${pkgdir}/usr/include/chromeos/net-base/network_config.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/network_priority.h" \
    "${pkgdir}/usr/include/chromeos/net-base/network_priority.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/proc_fs_stub.h" \
    "${pkgdir}/usr/include/chromeos/net-base/proc_fs_stub.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/process_manager.h" \
    "${pkgdir}/usr/include/chromeos/net-base/process_manager.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/rtnl_handler.h" \
    "${pkgdir}/usr/include/chromeos/net-base/rtnl_handler.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/rtnl_listener.h" \
    "${pkgdir}/usr/include/chromeos/net-base/rtnl_listener.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/rtnl_message.h" \
    "${pkgdir}/usr/include/chromeos/net-base/rtnl_message.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/socket.h" \
    "${pkgdir}/usr/include/chromeos/net-base/socket.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/socket_forwarder.h" \
    "${pkgdir}/usr/include/chromeos/net-base/socket_forwarder.h"
  install -Dm644 "${srcdir}/work/chromeos-headers/net-base/technology.h" \
    "${pkgdir}/usr/include/chromeos/net-base/technology.h"
  install -Dm644 "${srcdir}/work/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
