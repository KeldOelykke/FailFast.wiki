[EnumNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/enums/EnumNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testEnumNullFailNoMessage() {
		EFoo referenceNull = null;
		try
		{
			if(checker.isEnumNull(this, referenceNull))
			{
				failer.failEnumNull(this, "referenceNull");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testEnumNullFailMessage() {
		EFoo referenceNull = null;
		try
		{
			if(checker.isEnumNull(this, referenceNull))
			{
				failer.failEnumNull(this, "referenceNull", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testEnumNotNullNoFail() {
		EFoo referenceNotNull = EFoo.VALUE_A;
		if(checker.isEnumNull(this, referenceNotNull))
		{
			failer.failEnumNull(this, "referenceNotNull");
		}
		assertTrue("Expected referenceNotNull to pass the null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*EnumNullTest.testEnumNullFailMessage: Enum 'referenceNull'(null) is null. Extra info goes here.*

*EnumNullTest.testEnumNullFailNoMessage: Enum 'referenceNull'(null) is null.*
