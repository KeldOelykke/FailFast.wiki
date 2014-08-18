[BooleanDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/booleans/BooleanDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testBooleanDefaultFailNoMessage() {
		Boolean referenceA = Boolean.FALSE;
		try
		{
			if(checker.isBooleanDefault(this, referenceA))
			{
				failer.failBooleanDefault(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testBooleanDefaultFailMessage() {
		Boolean referenceA = Boolean.FALSE;
		try
		{
			if(checker.isBooleanDefault(this, referenceA))
			{
				failer.failBooleanDefault(this, "referenceA", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testBooleanNullNoFail() {
		Boolean referenceA = null;
		if(checker.isBooleanDefault(this, referenceA))
		{
			failer.failBooleanDefault(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testBooleanNotDefaultNoFail() {
		Boolean referenceA = Boolean.TRUE;
		if(checker.isBooleanDefault(this, referenceA))
		{
			failer.failBooleanDefault(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testBooleanChangedDefaultFail() {
		Boolean referenceA = Boolean.TRUE;
		checker.setBooleanDefault(referenceA);
		try
		{
			if(checker.isBooleanDefault(this, referenceA))
			{
				failer.failBooleanDefault(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}