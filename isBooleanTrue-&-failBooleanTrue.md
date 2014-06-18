[BooleanTrueTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/booleans/BooleanTrueTest.java):

	@Test(expected=FailFastException.class)
	public void testBooleanTrueFailNoMessage() {
		Boolean referenceA = Boolean.TRUE;
		try
		{
			if(checker.isBooleanTrue(this, referenceA))
			{
				failer.failBooleanTrue(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testBooleanTrueFailMessage() {
		Boolean referenceA = Boolean.TRUE;
		try
		{
			if(checker.isBooleanTrue(this, referenceA))
			{
				failer.failBooleanTrue(this, "referenceA", "additional info");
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
		if(checker.isBooleanTrue(this, referenceA))
		{
			failer.failBooleanTrue(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	@Test
	public void testBooleanFalseNoFail() {
		Boolean referenceA = Boolean.FALSE;
		if(checker.isBooleanTrue(this, referenceA))
		{
			failer.failBooleanTrue(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}