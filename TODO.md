# TODO: Remove Authentication from FastAPI Backend

- [x] Remove user_routes inclusion from main.py (if present)
- [x] Delete or remove user_routes.py file
- [x] Remove all Depends(user_service.get_current_active_user) from fir_routes.py
- [x] Remove authorization checks (owner_id checks) from fir_routes.py
- [x] Modify fir_service.create_fir to not require user_id parameter
- [x] Update fir_model.FIR creation to handle optional owner_id
- [x] Test that FIR endpoints are accessible without authentication
