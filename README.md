```nix
# Breno Costa, full-stack developer
{ config, pkgs, ... }:

{
  work = {
    focus = "web products, from database to screen";
    screen = [ "TypeScript" "React" "TanStack" "Tailwind" ];
    server = [ "Bun" "Elysia" "Drizzle" "PostgreSQL" ];
    infra = [ "AWS" "Terraform" "Docker" ];
  };

  # my work lives in private repositories
  system.nixos.enable = true;
  reading = [ "comics" ];
}
```
